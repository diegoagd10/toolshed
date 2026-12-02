---
name: deploy-toolshed
description: Deploy toolshed to production on svc-master - ship main to the NAS, build, restart, verify, roll back on failure. Use when the owner asks to deploy toolshed, or to prepare a deploy (build only, no restart).
---

# Deploy toolshed

Production is svc-master. [`deploy/README.md`](../../../deploy/README.md) describes the server, how it is reached and the UGOS gotchas; read it before the first deploy of a session. Every command runs from the repo root on the owner's laptop.

```sh
S=/volume1/docker/toolshed
E=deploy-evidence/$(date -u +%Y%m%dT%H%M%SZ); mkdir -p "$E"
```

Save the output of every step to `$E/<step>.txt`. The owner reads the evidence, so each step shows what was there before and what is there after.

Two paths: **deploy** runs every step; **build only** stops after step 3 and restarts nothing.

## 1. Target

A deploy restarts production. It starts only on the owner's written request that names it ("deploy toolshed"); a bare "yes" is not one.

```sh
git fetch origin && T=$(git rev-parse origin/main)
gh run list --repo diegoagd10/toolshed --workflow ci.yml --commit "$T" --json conclusion -q '.[0].conclusion'
ssh svc-master "cat $S/REVISION 2>/dev/null; cd $S && docker compose ps"
```

Done when CI on `$T` is `success`. Anything else ends the deploy: report the CI state. If `REVISION` already equals `$T` and the containers are healthy, report "already running" and stop.

## 2. Ship

```sh
ssh svc-master "test \"\$(stat -c %a $S)\" = 700 && cd $S && rm -rf src drizzle tailscale scripts deploy"
git archive "$T" | ssh svc-master "tar -C $S -xf -"
ssh svc-master "cd $S && cp deploy/svc-master/compose.override.yml compose.override.yml && chmod 600 .env && docker compose config -q"
ssh svc-master "cmp -s $S/deploy/svc-master/traefik-toolshed.yml /volume1/docker/traefik/dynamic/toolshed.yml || { cp $S/deploy/svc-master/traefik-toolshed.yml /volume1/docker/traefik/dynamic/toolshed.yml && chmod 644 /volume1/docker/traefik/dynamic/toolshed.yml; }"
```

The folders are replaced whole, so a file deleted from the repo leaves the server too. Done when `docker compose config -q` exits 0. If the stack folder is not mode 700, stop and tell the owner: every file inside it would be writable by any NAS user.

## 3. Build

```sh
ssh svc-master "cd $S && C=\$(docker compose ps -q toolshed) && { [ -z \"\$C\" ] || docker image tag \"\$(docker inspect -f '{{.Image}}' \$C)\" toolshed:previous; } && docker compose build toolshed && docker compose pull -q ts"
ssh svc-master "docker image inspect toolshed -f '{{.Created}}'"
```

`toolshed:previous` is the image the running container uses, kept for the rollback. Done when the image's creation time is from this run. **Build only ends here:** report it and restart nothing.

## 4. State

```sh
ssh svc-master "cd $S && test -s data/toolshed.db && test \"\$(stat -c %a data)\" = 700 && docker run --rm --entrypoint test -v $S/ts-state:/s:ro \$(docker compose config --images | grep tailscale/) -s /s/tailscaled.state && echo state-ok"
```

Done when it prints `state-ok`. Otherwise stop: without the database toolshed starts empty, and without the node state `ts` joins the tailnet as a new node instead of `toolshed`.

## 5. Back up

```sh
ssh svc-master "cd $S && mkdir -p backups && chmod 700 backups && scripts/backup.sh backups"
```

Done when it prints the path of a new `.db`. With no toolshed container running (the first start on a new server), skip this step and step 3's rollback tag: the backup was taken on the old server.

## 6. Restart

```sh
ssh svc-master "cd $S && docker compose up -d --no-build --wait"
```

Done when it exits 0, which means both healthchecks passed. Any failure here or in step 7 goes to **Roll back**.

## 7. Verify

```sh
PUB=$(ssh svc-master "grep ^PUBLIC_URL= $S/.env | cut -d= -f2-")
ADM=$(ssh svc-master "grep ^ADMIN_URL= $S/.env | cut -d= -f2-")
LAN=$(ssh -G svc-master | awk '$1 == "hostname" {print $2}')
curl -s -o /dev/null -w '%{http_code}\n' "$PUB/health"
curl -s -o /dev/null -w '%{http_code}\n' -X POST "$PUB/mcp"
curl -s -o /dev/null -w '%{http_code}\n' --resolve "${ADM#https://}:443:$LAN" "$ADM/login"
ssh svc-master "cd $S && docker compose exec ts tailscale serve status; ss -tln | grep -c ':4400 '"
```

Done when the three codes are `200`, `401` and `200`, Serve says `(tailnet only)`, and the count is `0`. Then record the revision:

```sh
ssh svc-master "echo $T > $S/REVISION"
```

The deploy is finished only after the owner confirms one of their agents ran a tool through toolshed. Until then, report it as verified and waiting for that confirmation.

## Roll back

```sh
ssh svc-master "cd $S && docker image tag toolshed:previous toolshed && docker compose up -d --no-build --wait"
```

Then run step 7 again, without recording the revision. With no `toolshed:previous` (a first start), there is nothing to roll back to: report it, and the migration guide's way back applies.

If `git diff --quiet <old REVISION> "$T" -- drizzle` exits 1, the new version may have migrated the database, and the old one can fail against it. Restoring step 5's backup discards everything written since then, so it needs the owner's written approval; the commands are in `deploy/README.md`.

## Report

A table with one row per step and its result, the revision before and after, and the evidence folder.
