# Fleet Onboarding Runbook

**Impact:** CRITICAL  
**Tags:** onboarding, tunnel, tailscale, healthz

Abstract runbook for adding a **new fleet machine** (shop box, Hetzner brain, Pi). Pair with `cloudflare-specialist` `zero-trust-tunnels.md`.

## Sequence (order matters)

```
1. OS hardening
2. Tailscale + SSH
3. Coolify install + claim admin
4. ONE cloudflared tunnel (named after machine)
5. Deploy services + Traefik FQDNs
6. Access apps (dashboard BEFORE dependent deploys)
7. Healthz monitor targets
8. Verify no public inbound exposure
```

## Step detail

### 1. OS hardening

- Ubuntu LTS (or fleet standard)
- Full disk encryption where available
- `tailscale up --ssh`
- Ubuntu Pro / livepatch if applicable
- **Gotcha — :443 belongs to Traefik.** On a Coolify host the `coolify-proxy` (Traefik) container binds `0.0.0.0:443`. A `tailscale serve --https=443` binds the Tailscale addresses on the same port, and whichever starts second at boot loses (Coolify doesn't retry the proxy and still reports healthy on `:8000`). Put tailnet-only services on a high port (`--https=8443`, `9443`, …), never 443. Check with `ss -ltnp | grep ':443'` — a `100.x.y.z:443` listener is Tailscale.

### 2. Coolify

- Install via official script
- Claim admin **immediately**
- Register server in Coolify with SSH key

### 3. Tunnel

- **One tunnel per machine** — routes added inside as services appear
- Run `cloudflared` **declaratively**, so it comes back on its own after a reboot *and* after a rebuild-from-snapshot:
  - **systemd** service (dashboard connector command), or
  - a **Coolify Docker Compose resource** (`network_mode: host`, `restart: unless-stopped`, token from env), so it is part of the box's declared state.
  - An ad-hoc `docker run --restart unless-stopped` survives a reboot but not a fresh disk. Prove the shape with a restore drill.
- Check which shape a box uses before you `systemctl` (`docker ps` vs `systemctl status cloudflared`)
- Deleting tunnel may leave stale DNS CNAMEs — clean zone before re-add

### 4. Access policies

| Audience | Policy |
|----------|--------|
| Humans | Email allow-list |
| Monitors / Workers | Service Auth on path-scoped app (e.g. `/api/health`) |
| Websocket hosts | No Access — use app-level auth |

**Most specific path wins** between overlapping apps.

### 5. Healthz

Before merging code that probes a new URL:

1. Create Access Service Auth app for health path
2. Add monitor target with `redirect: 'manual'` (302 = DOWN)
3. Deploy monitor change

### 6. Exposure verification

From cellular (not tailnet):

- Hit literal public IPv6:port for a published Docker port — should **fail**
- Confirm only tunnel hostnames resolve and pass Access

Docker **bypasses ufw** — never treat host firewall as sufficient. On a cloud VPS the real control is the **provider firewall** (e.g. a Hetzner Cloud Firewall allowing inbound TCP 22 + ICMP only, or nothing but ICMP if SSH is tailnet-only). Make attaching it an explicit onboarding step, then verify it from cellular as above. Repeat that check on a schedule (e.g. quarterly).

**Coolify web terminal through a tunnel:** the terminal's websocket uses port 6002. A tunnel that publishes only the dashboard (`:8000`) and realtime (`:6001`) leaves the terminal broken, so do shell work over Tailscale SSH.

## Post-onboarding

- Add Sentinel / disk alerts in Coolify
- Schedule DB backups to R2 (Coolify scheduled backups for Coolify DB resources; a `pg_dump` job + freshness alert for Compose-stack Postgres — see `docker-compose-services.md`)
- Record the machine in your fleet inventory (hostname table, tunnel, Access apps, service tokens) — one SSOT, not a copy per repo.

## References

- [Cloudflare Tunnels (Coolify)](https://coolify.io/docs/integrations/cloudflare/tunnels)
- [Automated Docker cleanup](https://coolify.io/docs/knowledge-base/server/automated-docker-cleanup)
