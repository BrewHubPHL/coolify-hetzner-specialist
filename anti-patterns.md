# Anti-Patterns

## Coolify

### ❌ Leaving instance unclaimed after install
Scanners register open Coolify panels.

### ❌ Wrong container port in FQDN mapping
502 loop — app listens on different port than Traefik expects.

### ❌ App binds 127.0.0.1 only inside container
Traefik can't reach it — use `0.0.0.0`.

### ❌ Changing Supabase pooler tenant ID after first deploy
Requires DB migrations — set pre-boot.

### ❌ Overriding Doppler-managed secrets in Coolify UI accidentally
Shadows entrypoint contract; causes prod/staging drift.

## Hetzner / network

### ❌ Relying on ufw to block Docker-published ports
Docker iptables rules bypass ufw.

### ❌ Skipping snapshot before major cutover
No fast rollback.

### ❌ Public `:8000` Coolify dashboard without Access
Admin plane exposed.

## Traefik / tunnels

### ❌ Tunnel route to Traefik `:80` with HTTPS redirect enabled
Infinite redirect — use `https://localhost:443` + origin SNI.

### ❌ Access policy on websocket hostname
Handshake can't complete login redirect.

### ❌ Deploy monitor before Access Service Auth exists
False outage pages.

## Operations

### ❌ One tunnel per hostname
Orphan DOWN tunnels + stale DNS.

### ❌ Backup configured but never restore-tested
Discover corrupt backups during incident.

### ❌ Building heavy images on tiny VPS without build server
OOM during deploy — use external build server or GitHub Actions.

### ❌ Building heavy images on the app box at all
Even when it fits, every redeploy runs a full `pip install` next to live traffic. Build in CI, push to a registry, pull on the box.

### ❌ Plain Redeploy to pick up a new image at an unchanged commit
Coolify reuses the cached image for that app+SHA. Use Force Rebuild.

### ❌ Compose-stack Postgres trusted to Coolify DB backups
A raw Compose app's database isn't a Coolify DB resource. Run your own `pg_dump` → off-box job and alert on its freshness.

### ❌ `tailscale serve --https=443` on a Coolify host
Collides with Traefik on :443 — whichever binds second at boot loses. Use a high port.

## Agents

### ❌ Quoting Coolify install script from memory
Fetch current docs — URL/script changes.
