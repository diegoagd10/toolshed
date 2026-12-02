# Deployment

toolshed runs in production on **svc-master**, a UGREEN NAS running UGOS Pro. There is no automatic deploy: nothing runs when you merge to `main`. To deploy, type `/deploy-toolshed` in a Claude Code session in this repo. Typing it is the approval, and Claude follows [`.claude/skills/deploy-toolshed/SKILL.md`](../.claude/skills/deploy-toolshed/SKILL.md). The NAS builds the image itself from the source of `main`.

This page has two tutorials (setting up a server once, and deploying a new version), then the reference both rely on.

## How it fits together

```text
agents (Claude Code, Codex, Grok Bot, Hermes)
  └─ https://toolshed.<TAILNET>.ts.net         tailnet only
       └─ ts container (Tailscale Serve, node "toolshed", tag:toolshed)
            └─ toolshed:4400                    agent port

you, from any device on the tailnet
  └─ https://toolshed-admin.<TAILNET>.ts.net   tailnet only
       └─ ts-admin container (Tailscale Serve, node "toolshed-admin", tag:toolshed-admin)
            └─ toolshed:4401                    admin port
```

Each node serves one port, the same way the NAS serves the Traefik and UGOS dashboards (`traefik.<TAILNET>.ts.net`, `ugos.<TAILNET>.ts.net`). No Traefik route and no DNS record point at toolshed. Port 4400 is reached only through the `toolshed` node: anyone who reaches it directly chooses the address the rate limits see, so never give it a route or a tunnel.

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

When the app moves from another server, copy that server's `.env` instead, so the password and `PUBLIC_URL` stay the same. `ADMIN_URL` becomes `https://toolshed-admin.<TAILNET>.ts.net` in step 4.

**Check:** `ssh svc-master 'stat -c "%a %n" /volume1/docker/toolshed /volume1/docker/toolshed/data /volume1/docker/toolshed/.env'` prints `700`, `700` and `600`.

### 3. Give the agent node its state

The `ts` container is the node `toolshed`, and `ts-state/` is its identity: its name, address, certificate and `tag:toolshed`. Agents know it by that name, so exactly one copy may run.

- **Moving from another server:** stop both services there, then copy its state folder into `ts-state/`. The files belong to root, so a throwaway container of the Tailscale image packs and unpacks them:

  ```sh
  ssh <old> 'docker run --rm --entrypoint tar -v <old state dir>:/s:ro tailscale/tailscale:v1.104.7 -C /s -cf - .' \
    | ssh svc-master 'docker run --rm -i --entrypoint tar -v /volume1/docker/toolshed/ts-state:/s tailscale/tailscale:v1.104.7 -C /s -xpf -'
  ```

  Copy `data/` the same way (a plain `tar` is enough, it belongs to uid 1000), then run `chmod 700` on it again.
- **A brand-new node:** in the Tailscale admin console, make an auth key with the tag `tag:toolshed`, not ephemeral, and put it in `.env` as `TS_AUTHKEY`. The first start logs in with it; after that it is ignored, but `compose.yml` requires it set.

**Check:** with a moved node, `ssh svc-master 'docker run --rm --entrypoint ls -v /volume1/docker/toolshed/ts-state:/s:ro tailscale/tailscale:v1.104.7 /s'` lists `tailscaled.state`.

### 4. Give the dashboard its own node

The `ts-admin` container, from [`deploy/svc-master/compose.override.yml`](../deploy/svc-master/compose.override.yml), is the node `toolshed-admin`. Its Serve config, [`deploy/svc-master/tailscale-admin/serve.json`](../deploy/svc-master/tailscale-admin/serve.json), sends `https://toolshed-admin.<TAILNET>.ts.net` to port 4401, tailnet only.

1. In the Tailscale policy, add `tag:toolshed-admin` to `tagOwners`, next to `tag:toolshed`. If the policy limits who reaches which tag, give it only your own devices: agents need `tag:toolshed` alone.
2. Make an auth key with the tag `tag:toolshed-admin`, not ephemeral.
3. Store it and the new `ADMIN_URL`. The key is typed into a hidden prompt on the NAS, so it never shows on screen or reaches the laptop's shell history:

   ```sh
   ssh -t svc-master 'cd /volume1/docker/toolshed && read -rsp "Auth key: " K && echo && sed -i "/^TS_ADMIN_AUTHKEY=/d" .env && printf "TS_ADMIN_AUTHKEY=%s\n" "$K" >> .env && sed -i "s|^ADMIN_URL=.*|ADMIN_URL=https://toolshed-admin.<TAILNET>.ts.net|" .env && chmod 600 .env'
   ```

The first start logs in with the key; after that `ts-admin-state/` is the node's identity and the key is ignored.

**Check:** `ssh svc-master 'cd /volume1/docker/toolshed && grep -c ^TS_ADMIN_AUTHKEY= .env && grep ^ADMIN_URL= .env && stat -c %a .env'` prints `1`, the new URL and `600`.

### 5. Deploy

Type `/deploy-toolshed`. The first start is an ordinary deploy, described in the next tutorial. It skips the backup, since nothing runs yet, and the state test of every node made with a new key.

**Check:** the skill's report ends with every check passing, and the dashboard opens at `ADMIN_URL`.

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
   | Verify     | `/health` 200, `/mcp` without a key 401, dashboard 200, both nodes tailnet only, 4400 closed |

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
| `ts-state/`            | The agent node `toolshed`, owned by root                                                          |
| `ts-admin-state/`      | The dashboard node `toolshed-admin`, owned by root                                                |
| `backups/` (700)       | The copy taken before each deploy                                                                 |

### UGOS

- **Every new file on `/volume1` is `rwxrwxrwx`**, whatever the umask, through an ACL. The folder's mode 700 keeps other users out; run `chmod 600 .env` after editing it and `chmod 700 data` after unpacking it. The skill checks both.
- **No `git`, and `scp` to `/volume1` is refused.** Files go through ssh as a `tar` stream or with `cat >`.
- **SSH to the NAS's tailnet address is dropped** by a UGOS rule (`UG_SSH_INPUT`) that accepts only private LAN ranges. `ssh svc-master` uses the LAN address; away from home, Tailscale reaches it through the subnet route.
- **`ts-state/` and `ts-admin-state/` belong to root.** Read and write them through a container of the Tailscale image, as in step 3.

### Move to another server

Follow the setup tutorial on the new server, with step 3's "moving" path: back up and stop the old stack, then copy `data/`, `ts-state/` and `ts-admin-state/` (the same way as `ts-state/`, which makes step 4 unnecessary), and deploy. Agents and you keep the same addresses and keys, because the nodes don't change.
