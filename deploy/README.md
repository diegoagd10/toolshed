# Deploying toolshed

Production runs on **svc-master**, a UGREEN NAS running UGOS Pro. Deploys are manual: the owner asks Claude to deploy, and Claude follows [`.claude/skills/deploy-toolshed/SKILL.md`](../.claude/skills/deploy-toolshed/SKILL.md). Merging to `main` deploys nothing. The NAS builds the image itself from the source of `main`.

## The server

Everything lives in `/volume1/docker/toolshed` (mode 700) on svc-master:

| Path                  |                                                                                                    |
| --------------------- | -------------------------------------------------------------------------------------------------- |
| The source of `main`  | Unpacked from `git archive` on every deploy. `src`, `drizzle`, `tailscale`, `scripts` and `deploy` are replaced whole |
| `REVISION`            | The commit running, written once a deploy passes its checks                                        |
| `compose.override.yml`| A copy of [`svc-master/compose.override.yml`](svc-master/compose.override.yml)                     |
| `.env` (600)          | The variables in the root README. Only on the server, never in git                                 |
| `data/` (700)         | `toolshed.db` and the stored files, owned by uid 1000 (`node` in the container)                    |
| `ts-state/`           | The Tailscale node `toolshed`, owned by root                                                       |
| `backups/` (700)      | The `VACUUM INTO` copy taken before each deploy                                                    |

The dashboard's route is `/volume1/docker/traefik/dynamic/toolshed.yml`, a copy of [`svc-master/traefik-toolshed.yml`](svc-master/traefik-toolshed.yml). The NAS's Traefik reloads that folder on its own.

## How it is reached

- **Agents:** `https://toolshed.<TAILNET>.ts.net`. The `ts` container serves it inside the tailnet only and passes it to `toolshed:4400` on the stack's own network. That is the only way to port 4400.
- **Dashboard:** `https://toolshed.local.dagdappshub.com`. A Cloudflare DNS record `toolshed.local`, type A, DNS only, points at the NAS's LAN address. It wins over the `*.local` wildcard while other apps still live elsewhere. The NAS's Traefik passes it to `toolshed-admin:4401` on the `proxy` network.

Port 4400 never gets a Traefik route or a tunnel: anyone who reaches it directly chooses the address the rate limits see. Traefik and cloudflared share the `proxy` network with toolshed, so this rests on their configuration.

## The Tailscale node

`ts-state/` is the node's identity: whoever runs it is `toolshed`, with its address, certificate and `tag:toolshed`. Run exactly one copy. To move the node, stop both services on the old server, copy `ts-state/`, then start the new one. Keys, grants and agents keep working because nothing about the node changes. `TS_AUTHKEY` is only read by a node with no state; with the state in place it is ignored, but `compose.yml` requires it set.

## UGOS

- **Every new file on `/volume1` is `rwxrwxrwx`**, whatever the umask, through an ACL. The stack folder's mode 700 keeps other users out of everything inside it. Run `chmod 600 .env` after editing it and `chmod 700 data` after unpacking it. The skill checks both.
- **No `git`, and `scp` to `/volume1` is refused.** Files go through ssh as a `tar` stream.
- **SSH to the NAS's tailnet address is dropped** by a UGOS rule (`UG_SSH_INPUT`) that only accepts private LAN ranges. `ssh svc-master` uses the LAN address; away from home, Tailscale reaches it through the subnet route.
- **`ts-state/` belongs to root.** Read and write it through a container of the Tailscale image, for example `docker run --rm --entrypoint tar -v <dir>:/s <ts image> -C /s -cf - .`.

## Roll back by hand

The skill tags the image that ran before a deploy as `toolshed:previous`:

```sh
cd /volume1/docker/toolshed
docker image tag toolshed:previous toolshed && docker compose up -d --no-build --wait
```

If the deploy changed `drizzle/`, the database may already be migrated forward. Restoring the backup discards everything written since it was taken:

```sh
docker compose stop toolshed
cp backups/<file>.db data/toolshed.db && rm -f data/toolshed.db-wal data/toolshed.db-shm && chmod 600 data/toolshed.db
docker compose up -d --no-build --wait
```

## Move to another server

1. On the new host, make the stack folder (700) with `data/` (700) and `ts-state/`, and copy `.env` (600).
2. Run the skill's build-only path, so the image is ready.
3. Back up, then stop both services on the old host.
4. Copy `data/` and `ts-state/` (the latter through a container, as above).
5. Deploy with the skill. Agents are back once it passes.
6. Point the `toolshed.local` DNS record at the new host and move the Traefik route.
