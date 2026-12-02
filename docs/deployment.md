# Deployment

toolshed runs in production on **svc-master**, a UGREEN NAS running UGOS Pro. There is no automatic deploy: nothing runs when you merge to `main`. To deploy, type `/deploy-toolshed` in a Claude Code session in this repo. Typing it is the approval, and Claude follows [`.claude/skills/deploy-toolshed/SKILL.md`](../.claude/skills/deploy-toolshed/SKILL.md). The NAS builds the image itself from the source of `main`.

This page has two tutorials (setting up a server once, and deploying a new version), then the reference both rely on.

## How it fits together

```text
agents (Claude Code, Codex, Grok Bot, Hermes)
  └─ https://toolshed.<TAILNET>.ts.net        tailnet only
       └─ ts container (Tailscale Serve, node "toolshed", tag:toolshed)
            └─ toolshed:4400                   agent port, on the stack's own network

you, on the LAN or on Tailscale
  └─ https://toolshed.local.dagdappshub.com
       └─ Cloudflare DNS: toolshed.local → the NAS's LAN address (DNS only)
            └─ the NAS's Traefik (shared by every NAS app)
                 └─ toolshed-admin:4401        admin port, on the "proxy" network
```

Port 4400 is reached only through Tailscale Serve. Never give it a Traefik route or a tunnel: anyone who reaches it directly chooses the address the rate limits see. Traefik and cloudflared share the `proxy` network with toolshed, so this rests on their configuration.

## Tutorial: set up toolshed on svc-master

Do this once per server. Every command runs on your laptop, in this repo. `ssh svc-master '…'` runs the quoted part on the NAS and shows the result on your laptop. Each step ends with a **Check**: don't go on until it passes.

### 1. Check the NAS has what a deploy needs

The skill builds with buildx, streams files with `tar` and backs up with `bash`. Ports 4400 and 4401 must be free.

```sh
ssh svc-master 'docker buildx version && docker compose version && which tar sqlite3 bash && ss -tln | grep -cE ":(4400|4401) "'
```

**Check:** two versions, three paths, and `0`.

### 2. Make the app folder and its secrets file

Every NAS app lives in `/volume1/docker/<app>`. On `/volume1` every new file comes out readable and writable by every user, whatever the umask, so the folder is closed with mode 700. The `.env` holds the variables in the root README and never goes to git.

```sh
ssh svc-master 'mkdir -p /volume1/docker/toolshed/data /volume1/docker/toolshed/ts-state && chmod 700 /volume1/docker/toolshed /volume1/docker/toolshed/data'
ssh svc-master 'cat > /volume1/docker/toolshed/.env && chmod 600 /volume1/docker/toolshed/.env' < .env
```

When the app moves from another server, copy that server's `.env` instead, so the password and the URLs stay the same.

**Check:** `ssh svc-master 'stat -c "%a %n" /volume1/docker/toolshed /volume1/docker/toolshed/data /volume1/docker/toolshed/.env'` prints `700`, `700` and `600`.

### 3. Give the Tailscale node its state

The `ts` container is the node `toolshed`, and `ts-state/` is its identity: its name, address, certificate and `tag:toolshed`. Exactly one copy may run.

- **Moving from another server:** stop both services there, then copy its state folder into `ts-state/`. The files belong to root, so a throwaway container of the Tailscale image packs and unpacks them:

  ```sh
  ssh <old> 'docker run --rm --entrypoint tar -v <old state dir>:/s:ro tailscale/tailscale:v1.104.7 -C /s -cf - .' \
    | ssh svc-master 'docker run --rm -i --entrypoint tar -v /volume1/docker/toolshed/ts-state:/s tailscale/tailscale:v1.104.7 -C /s -xpf -'
  ```

  Copy `data/` the same way (a plain `tar` is enough, it belongs to uid 1000), then run `chmod 700` on it again.
- **A brand-new node:** in the Tailscale admin console, make an auth key with the tag `tag:toolshed`, not ephemeral, and put it in `.env` as `TS_AUTHKEY`. The first start logs in with it; after that it is ignored, but `compose.yml` requires it set.

**Check:** with a moved node, `ssh svc-master 'docker run --rm --entrypoint ls -v /volume1/docker/toolshed/ts-state:/s:ro tailscale/tailscale:v1.104.7 /s'` lists `tailscaled.state`.

### 4. Add the dashboard to the NAS's Traefik

svc-master already runs one Traefik for every app, in `/volume1/docker/traefik`. toolshed doesn't bring its own. How it is configured:

- **Routes are files.** Traefik reads only the folder `/volume1/docker/traefik/dynamic` (file provider, no `docker.sock`, no labels), one file per app, such as `jellyfin.yml`. A new file is picked up in 2–3 seconds with no restart; a broken file is logged and the previous config stays active.
- **One certificate for every app:** the wildcard `*.local.dagdappshub.com`, from Let's Encrypt through Cloudflare's DNS challenge (`certResolver: cloudflare`). Each route asks for it with `tls.domains`.
- **Apps are reached on the `proxy` network.** toolshed's compose override joins it with the alias `toolshed-admin`.
- The Traefik stack itself (its compose file and the copies of its routes) is described in Self-Hosting-Management's `nas-setup.md`.

Add toolshed's route, following `jellyfin.yml`:

```sh
ssh svc-master 'cat > /volume1/docker/traefik/dynamic/toolshed.yml && chmod 644 /volume1/docker/traefik/dynamic/toolshed.yml' <<'EOF'
# toolshed dashboard (admin port 4401). "toolshed-admin" = alias on the "proxy" network.
# Agents reach port 4400 only through Tailscale Serve, so no route points at it.
http:
  routers:
    toolshed:
      rule: "Host(`toolshed.local.dagdappshub.com`)"
      entryPoints: [websecure]
      service: toolshed
      tls:
        certResolver: cloudflare
        domains:
          - main: "*.local.dagdappshub.com"
  services:
    toolshed:
      loadBalancer:
        servers:
          - url: "http://toolshed-admin:4401"
EOF
```

**Check:** `ssh svc-master 'docker logs traefik --since 2m 2>&1 | grep -i -E "error|toolshed"'` prints nothing. Until toolshed runs, the route answers 502, and nobody reaches it before the DNS record in step 6.

### 5. Deploy

Type `/deploy-toolshed`. The first start is an ordinary deploy, described in the next tutorial. It skips the backup, since nothing runs yet.

**Check:** the skill's report ends with every check passing.

### 6. Point the dashboard hostname at the NAS

In Cloudflare, zone `dagdappshub.com`, DNS: add an `A` record `toolshed.local` with the NAS's LAN address, proxy **off** (DNS only), TTL Auto. A specific record wins over the `*.local` wildcard while other apps still live elsewhere. Once every app is on the NAS, the wildcard points at it and this record goes.

**Check:** `getent hosts toolshed.local.dagdappshub.com` prints the NAS's LAN address, and the dashboard opens.

## Tutorial: deploy a new version

1. Merge to `main` and wait for CI to pass. The skill refuses a commit whose CI isn't green.
2. In a Claude Code session in this repo, type `/deploy-toolshed`. For only a build, with no restart, type `/deploy-toolshed build only`.
3. Claude runs the skill and reports each step:

   | Step       | What happens                                                                           |
   | ---------- | -------------------------------------------------------------------------------------- |
   | Target     | `origin/main`, its CI result, and the revision running now                             |
   | Ship       | `git archive` of `main` to the NAS; the compose override installed                     |
   | Build      | The running image tagged `toolshed:previous`, then the new image built                 |
   | State      | `data/toolshed.db` and the node state confirmed in place                               |
   | Back up    | `scripts/backup.sh` into `backups/`                                                    |
   | Restart    | `docker compose up -d --no-build --wait`; both healthchecks pass                       |
   | Verify     | `/health` 200, `/mcp` without a key 401, dashboard 200, Serve tailnet only, 4400 closed |

4. Ask one of your agents to run a tool, and tell Claude it worked. Until then the deploy is verified but not finished.

If the restart or the checks fail, Claude rolls back to `toolshed:previous` on its own. Restoring the database needs your written approval, because it drops what was written since the backup.

## Roll back by hand

```sh
ssh svc-master 'cd /volume1/docker/toolshed && docker image tag toolshed:previous toolshed && docker compose up -d --no-build --wait'
```

If the deploy changed `drizzle/`, the database may already be migrated forward, and the old version can fail against it. Restore the backup the skill took; this drops everything written since:

```sh
ssh svc-master 'cd /volume1/docker/toolshed && docker compose stop toolshed \
  && cp backups/<file>.db data/toolshed.db && rm -f data/toolshed.db-wal data/toolshed.db-shm && chmod 600 data/toolshed.db \
  && docker compose up -d --no-build --wait'
```

## Reference

### The app folder

Everything lives in `/volume1/docker/toolshed` (700):

| Path                   |                                                                                                   |
| ---------------------- | ------------------------------------------------------------------------------------------------- |
| The source of `main`   | Unpacked from `git archive` on each deploy. `src`, `drizzle`, `tailscale`, `scripts` and `deploy` are replaced whole |
| `REVISION`             | The commit running, written once a deploy passes its checks                                       |
| `compose.override.yml` | A copy of [`deploy/svc-master/compose.override.yml`](../deploy/svc-master/compose.override.yml)   |
| `.env` (600)           | Only on the server                                                                                |
| `data/` (700)          | `toolshed.db` and the stored files, owned by uid 1000 (`node` in the container)                  |
| `ts-state/`            | The Tailscale node, owned by root                                                                 |
| `backups/` (700)       | The copy taken before each deploy                                                                 |

The route in `/volume1/docker/traefik/dynamic/toolshed.yml` belongs to the Traefik stack, not to this folder. Deploys never touch it.

### UGOS

- **Every new file on `/volume1` is `rwxrwxrwx`**, whatever the umask, through an ACL. The folder's mode 700 keeps other users out; run `chmod 600 .env` after editing it and `chmod 700 data` after unpacking it. The skill checks both.
- **No `git`, and `scp` to `/volume1` is refused.** Files go through ssh as a `tar` stream or with `cat >`.
- **SSH to the NAS's tailnet address is dropped** by a UGOS rule (`UG_SSH_INPUT`) that accepts only private LAN ranges. `ssh svc-master` uses the LAN address; away from home, Tailscale reaches it through the subnet route.
- **`ts-state/` belongs to root.** Read and write it through a container of the Tailscale image, as in step 3.

### Move to another server

Follow the setup tutorial on the new server, with step 3's "moving" path: back up and stop the old stack, copy `data/` and `ts-state/`, deploy, then point the DNS record and the Traefik route at the new server. Agents keep their address and keys, because the node doesn't change.
