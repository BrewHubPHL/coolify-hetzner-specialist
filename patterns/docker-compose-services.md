# Docker Compose Services

**Impact:** HIGH  
**Tags:** compose, one-click, supabase, magic-env

## When to use Compose build pack

- One-click services (Supabase, Plausible, etc.)
- Multi-container apps (API + worker + redis)
- Custom `docker-compose.yml` with Coolify "magic" variables

## Magic environment variables

Coolify injects connection strings and hostnames — see docs for current list (`SERVICE_FQDN_*`, `COOLIFY_*`, etc.). Use these instead of hardcoding internal Docker DNS names when possible.

## Self-hosted Supabase on Coolify

Hetzner community tutorial pattern:

1. Deploy Supabase one-click / compose stack
2. Edit compose **before first boot** for pooler tenant ID (`POOLER_TENANT_ID`) — changing later needs migrations
3. Traefik routes for Studio/API — pair with Access at edge
4. Backups — depends on how the stack was deployed (see below). Don't assume Coolify's scheduled DB backup covers it.

### Backups for Postgres inside a Compose stack

- **One-click Service whose Postgres Coolify registers as a service database:** Coolify scheduled backups → S3/R2 may be available. Whether a compose-embedded database gets a Backups entry depends on the Coolify version, so confirm the entry exists for *this* database, run one backup, and restore it before you count on it.
- **Raw Docker Compose application (your own compose file) or anything without a Backups entry:** Coolify's DB backups don't see that Postgres, so a "backup" set up elsewhere in the UI captures nothing for it. Run a `pg_dump` → S3/R2 job yourself, from host cron or a Coolify Scheduled Task. Write to an **off-box** destination, never local disk only.
- **Either way, add a freshness alert** on the newest backup object (page if it's older than ~1 day). A dump job that has quietly stopped is the failure nobody notices until restore day. Restore-test on a schedule — see `backups-dr.md`.

Hand off RLS/Postgres patterns to `supabase-specialist`.

## Persistent storage

Map volumes in Coolify UI — survives redeploys. Bind mounts vs named volumes: prefer named volumes for databases.

## Pre/post deploy commands

- **Pre**: rarely needed
- **Post**: `prisma migrate`, `alembic upgrade` — idempotent scripts only

## Rolling updates

Enable health checks + rolling update strategy for zero-downtime on stateless web tiers — not for single-replica stateful DBs without failover.

## References

- [Docker Compose (Coolify)](https://coolify.io/docs/knowledge-base/docker/compose)
- [Hetzner Supabase tutorial](https://community.hetzner.com/tutorials/coolify-supabase-deploy/)
