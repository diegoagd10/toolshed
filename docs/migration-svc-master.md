# Moving toolshed from svc-01 to svc-master

Status: plan only. Nothing here has been run.

The goal is to run toolshed on svc-master, the UGREEN NAS, and then remove it from svc-01. Agents and the owner should see no change: the same `PUBLIC_URL`, `ADMIN_URL`, keys, sessions and owner password. `nas-setup.md` in Self-Hosting-Management already plans to move every service off svc-01 and svc-02 to the NAS and then retire both servers. This plan covers toolshed only. It does not retire svc-01, which still runs n8n, homepage, Uptime Kuma and Traefik.

## What runs today

| Piece          | svc-01 (now)                                                                                                    | svc-master (target)                                                                                             |
| -------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Host           | Ubuntu Server 24.04, amd64                                                                                      | UGOS Pro, amd64 (Intel), Docker from the App Center                                                             |
| Code and image | a clone of this repo, built on the host with `docker compose up -d --build`. No registry                        | the same. `build: .` in `compose.yml`                                                                           |
| Dashboard      | `https://toolshed.local.dagdappshub.com` → Traefik v3.5 → Docker labels on the external network `traefik-public` | Traefik v3.7 with the **file provider only** (no docker.sock), external network `proxy`, routes in `dynamic/`  |
| DNS            | `*.local` wildcard in Cloudflare → svc-01                                                                        | one grey-cloud A record per moved service → NAS, which overrides the wildcard (as Jellyfin does)               |
| Agents         | the `ts` container: tailnet node `toolshed`, `tag:toolshed`, Serve on `https://toolshed.<tailnet>.ts.net`       | the same container. The node is independent of the NAS's own `tailscale` subnet-router container               |
| State          | the `data` volume (`toolshed.db` plus stored files that expire after 24 h) and the `ts-state` volume            | the same named volumes, in project `toolshed` (`toolshed_data`, `toolshed_ts-state`)                           |
| Secrets        | `.env` (mode 600): `OWNER_PASSWORD`, `PUBLIC_URL`, `ADMIN_URL`, `TS_AUTHKEY`, maybe `MAX_DISK_MB`                | `/volume1/docker/toolshed/.env`, mode 600                                                                      |
| Backups        | `scripts/backup.sh` by hand. Nothing scheduled                                                                  | the same, to `/volume1/docker/toolshed/backups`                                                                |

GitHub has nothing to change. `ci.yml` runs `npm run check` and `scripts/e2e.sh docker` on `ubuntu-latest`. The repo has no self-hosted runner, no secrets, no variables, no environments, no webhooks and no deploy job. Deployment was manual on svc-01 and stays manual on the NAS.

The Traefik link on svc-01 comes from a compose file that is not in git (an override with `traefik.*` labels and the `traefik-public` network). The NAS cannot use labels, so it needs a route file and a smaller override instead.

## Decisions

| Decision                | Choice                                                                                                                                                                                                                                                                   | Why                                                                                                                                                                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Target host             | svc-master. **Confirm:** the request said both svc-master and svc-02                                                                                                                                                                                                       | `nas-setup.md` retires svc-02 as well, and svc-master is where Traefik, the wildcard certificate and Docker live now                                                                                                                       |
| Tailnet identity        | move the `ts-state` volume to the NAS, so the node stays `toolshed` with the same key                                                                                                                                                                                       | `PUBLIC_URL` stays the same, Claude Code, Codex and Grok Bot keep their config, and no auth key or admin-console step is needed. The cost: the two copies must never run at once                                                         |
| Data                    | a final `scripts/backup.sh` copy of `toolshed.db`, restored into an empty `toolshed_data`. Stored files are not moved                                                                                                                                                     | the database holds the keys, sessions and the link secret. Files expire in 24 h and agents re-upload, so losing the files in flight is acceptable                                                                                           |
| Volumes                 | keep the named volumes from `compose.yml`                                                                                                                                                                                                                                | the restore path in the README (uid 1000, mode 600, empty volume) is tested by `scripts/e2e.sh`. A bind mount under `/volume1/docker` would be a repo change for little gain                                                              |
| Proxy link on the NAS   | a file `compose.override.yml` next to the clone, not in git, that adds the `proxy` network to `toolshed`, and a route file `dynamic/toolshed.yml` in Traefik                                                                                                                 | this matches how the NAS runs Jellyfin and leaves `compose.yml` unchanged                                                                                                                                                                  |
| Admin hostname          | keep `toolshed.local.dagdappshub.com`                                                                                                                                                                                                                                      | `ADMIN_URL` stays the same, so the dashboard's origin check and its sessions keep working. The wildcard certificate on the NAS already covers it                                                                                         |
| How code reaches the NAS | `git archive` from a laptop, sent through `ssh nas 'tar -x ...'`, then a build on the NAS                                                                                                                                                                               | UGOS SFTP refuses `scp` to `/volume1`, and `git` may not be installed on UGOS                                                                                                                                                              |

## Steps that need written approval

Per CLAUDE.md, each of these waits for the owner to write the action itself, not just a yes. They are marked **[approval]** below.

- Stopping toolshed on svc-01 (the outage starts).
- Copying the Tailscale state out of svc-01 (it holds the node's private key).
- Adding the Cloudflare A record.
- Running `docker compose down -v` on svc-01 and deleting its `.env` and clone (cannot be undone).

## Phase 0. Inventory (read-only)

On svc-01:

1. Find the project: `docker compose ls`, then in its folder `docker compose config` and `ls -la`. Save the override file and record the project name, the volume names (`docker volume ls | grep -E 'data|ts-state'`), the running commit (`git rev-parse HEAD`, `git status`) and the `.env` variable names, without their values.
2. Check that nothing else uses toolshed's containers or networks, and that no cron job runs `scripts/backup.sh` (`crontab -l`, `ls /etc/cron.d`).
3. `docker stats --no-stream` for toolshed and `du` of the `data` volume.

On svc-master:

4. Free RAM (the container may use 1 GB), free disk on `/volume1`, `docker compose version`, `docker network ls | grep proxy`, and whether `git` exists.
5. Nothing is listening on host port 4401: `ss -tln | grep 4401`.
6. A copy of `/volume1/docker/traefik/dynamic/` before editing it.

In the Tailscale admin console:

7. A copy of the current policy. Note the `toolshed` node, its tag and that key expiry is off.

## Phase 1. Stage on the NAS (svc-01 stays live)

1. `mkdir /volume1/docker/toolshed`, then from a clone on the laptop at the commit from Phase 0, or at `main` if it is newer and deployable:
   `git archive HEAD | ssh nas 'tar -x -C /volume1/docker/toolshed'`
2. Write `/volume1/docker/toolshed/.env` with mode 600, with the same values as svc-01. Copy it through the laptop's password manager or `ssh svc-01 cat .../.env | ssh nas 'umask 077; cat > /volume1/docker/toolshed/.env'`. Keep `TS_AUTHKEY` set, since `compose.yml` requires it, even though the moved state means the key is not used.
3. Write `/volume1/docker/toolshed/compose.override.yml`:

   ```yaml
   services:
     toolshed:
       networks: [default, proxy]
   networks:
     proxy:
       external: true
   ```

4. Write `/volume1/docker/traefik/dynamic/toolshed.yml`. Traefik reloads it within seconds:

   ```yaml
   http:
     routers:
       toolshed:
         rule: 'Host(`toolshed.local.dagdappshub.com`)'
         entryPoints: [websecure]
         service: toolshed
         tls:
           certResolver: cloudflare
           domains:
             - main: '*.local.dagdappshub.com'
     services:
       toolshed:
         loadBalancer:
           servers:
             - url: 'http://toolshed:4401'
   ```

5. Build and start only the server, without `ts`, on an empty volume: `docker compose build && docker compose up -d --wait toolshed`.
6. Smoke test without touching DNS: `curl --resolve toolshed.local.dagdappshub.com:443:<NAS_IP> https://toolshed.local.dagdappshub.com/health` gives 200, and `/login` loads. From another machine on the LAN, `<NAS_IP>:4400` and `<NAS_IP>:4401` do not answer.
7. Inside the container, run a 20 MB merge and the two-bomb check from T9 (`too_much_memory`, `RestartCount` 0). This shows that `setpriv`, the read-only root and `mem_limit` behave on the UGOS kernel as they do on Ubuntu.
8. `docker compose down -v` on the NAS. This drops only the test volume, which holds a database nobody uses.

Rollback for this phase: remove `dynamic/toolshed.yml` and the folder. svc-01 is untouched.

## Phase 2. Cutover (about 10 minutes of downtime)

1. Tell the agents' owners. Pick a quiet time.
2. **[approval]** On svc-01: `docker compose stop ts`. Agents are cut off and the dashboard stays up.
3. On svc-01: `scripts/backup.sh /root/toolshed-final` while `toolshed` still runs, then `docker compose stop toolshed`.
4. **[approval]** Move the database and the tailnet state through the laptop, and keep no copy there:

   ```sh
   ssh svc-01 'cat /root/toolshed-final/toolshed-*.db' | ssh nas 'umask 077; cat > /volume1/docker/toolshed/restore.db'
   ssh svc-01 'docker run --rm -v <svc01_project>_ts-state:/s:ro alpine tar -C /s -cf - .' \
     | ssh nas 'docker run --rm -i -v toolshed_ts-state:/s alpine tar -C /s -xf -'
   ```

5. On the NAS, fill an empty data volume. The directory must belong to uid 1000 too, because a volume created by a throwaway container starts out owned by root:

   ```sh
   docker volume create toolshed_data
   docker run --rm -v toolshed_data:/data -v /volume1/docker/toolshed:/in:ro alpine \
     sh -c 'cp /in/restore.db /data/toolshed.db && chown 1000:1000 /data /data/toolshed.db && chmod 600 /data/toolshed.db'
   rm /volume1/docker/toolshed/restore.db
   ```

6. `docker compose up -d --wait` on the NAS. Both services start, and `ts` comes back as the same `toolshed` node.
7. **[approval]** In Cloudflare, add the A record `toolshed.local` → `<NAS_IP>`, grey cloud. The wildcard stays on svc-01 for the other services.

Rollback until Phase 4: `docker compose stop` on the NAS, delete the A record, then `docker compose start` on svc-01. Its volumes and state are still there. Keys made or revoked on the NAS after the cutover are lost unless a backup of the NAS database is restored on svc-01 first.

## Phase 3. Check

The same live checks as T10 and T11:

- [ ] `https://toolshed.local.dagdappshub.com` loads from the LAN and over the tailnet. The owner can sign in, and Keys lists the old keys.
- [ ] `docker exec <ts> tailscale serve status` says tailnet only. In the admin console there is one `toolshed` node, online, with no `toolshed-1`.
- [ ] From the tailnet, `<PUBLIC_URL>/health` and `/llms.txt` give 200, `/mcp` without a key gives 401, and `/`, `/keys` and `/login` give 404.
- [ ] From outside the tailnet, `<PUBLIC_URL>` does not resolve.
- [ ] Claude Code, Codex and Grok Bot each merge two real PDFs with their **existing** keys. Activity shows each call with `mcp`.
- [ ] The sixth `/pair` from one address gives 429.
- [ ] `ss -tln` on the NAS does not show 4400. 4401 is only on `127.0.0.1`.
- [ ] `scripts/backup.sh /volume1/docker/toolshed/backups` works on the NAS, and the copy opens.
- [ ] A restart of the NAS, when the owner picks the time: toolshed comes back by itself. UGOS turns off container autostart only after a reset-button rescue.
- [ ] Perf: idle `anon` memory under 120 MB, and two 10 MB merges in under 2 s.

## Phase 4. Retire toolshed from svc-01 (after a week with no problems)

1. On svc-01 the containers are already stopped. Run one last `scripts/backup.sh` on the **NAS** and keep it.
2. **[approval]** On svc-01: `docker compose down -v` in the toolshed folder, then delete the folder, its `.env` and `/root/toolshed-final`. This deletes the old `ts-state`, so the node can never run twice.
3. `docker network ls` and `docker image ls` on svc-01: remove the `toolshed` image if nothing else uses it.
4. Leave the Tailscale policy alone. It grants by tag, so `tag:toolshed:443` follows the node. Its tests that mention svc-01 go away when svc-01 itself is retired, not now.

## Phase 5. Docs

- This repo, through a PR: change the T10 note in `PLAN.md` ("Desplegado en svc-01") to svc-master, link this file, and record what the checks found.
- Self-Hosting-Management, through a PR: add `svc-master/traefik-dynamic/toolshed.yml` and a toolshed section in `nas-setup.md` with the folder, the override and the backup command. Move toolshed out of the "still on svc-01" list.

## Risks

| Risk                                                                      | How the plan handles it                                                                                                                                                       |
| ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Two `toolshed` nodes with one key fight, or the new one becomes `toolshed-1` | svc-01's `ts` is stopped before the state is copied, and its state is deleted in Phase 4. The admin console check in Phase 3 catches a duplicate                              |
| `toolshed` resolves to the wrong container on the `proxy` network           | the service alias `toolshed` is unique on `proxy`. Traefik's sidecar is called `traefik-ts`. The `curl --resolve` check in Phase 1 shows the route reaches the right container |
| UGOS's Docker or kernel does not honor `read_only`, `cap_drop` or memory limits like Ubuntu | Phase 1 step 7 runs the bomb check before any data moves                                                                                                                 |
| The UGOS firewall blocks Serve                                             | the `ts` container runs in userspace and only connects outward. The firewall already allows `172.16.0.0/12` for Docker and UDP 41641                                          |
| Restored files have the wrong owner and the server cannot write             | step 5 of Phase 2 sets uid 1000 on the folder and the file, and the server's health check fails at once if it cannot write                                                    |
| The NAS has no scheduled backup                                           | the same as svc-01 today. A scheduled `scripts/backup.sh` is a separate follow-up                                                                                             |

## Open questions for the owner

1. svc-master or svc-02? This plan assumes svc-master.
2. Is the commit running on svc-01 the one to deploy, or `main`?
3. Is losing the stored files that are less than 24 hours old acceptable, or should the whole `data` volume be copied?
