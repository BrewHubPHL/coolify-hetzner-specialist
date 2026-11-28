# Coolify Fundamentals

**Impact:** CRITICAL  
**Tags:** coolify, servers, resources, install

## What Coolify manages

| Concept | Meaning |
|---------|---------|
| **Server** | SSH-target Linux host (localhost or remote) |
| **Project / Environment** | Grouping (prod, staging) |
| **Resource** | App, database, or one-click service |
| **Destination** | Docker network target (standalone vs Swarm) |

## Install (self-hosted)

Official path — verify current script at [coolify.io/docs](https://coolify.io/docs/get-started/installation):

```bash
curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```

Post-install:

1. Open dashboard (default `:8000` — tunnel or SSH port-forward only in production)
2. **Create root user immediately** — unclaimed instances are scanned
3. Add SSH private key for remote servers
4. Validate server: Docker running, reachable via SSH

## Build packs

| Pack | Use |
|------|-----|
| **Nixpacks** | Auto-detect Node/Python/etc. |
| **Railpack** | Railway's successor to Nixpacks. Marked **Beta** in Coolify. Configure with `railpack.json` (in the Base Directory) and `RAILPACK_*` build variables — the exact variable list differs between doc versions, so check the docs for your Coolify version. Needs the Docker **Buildx** plugin on the build server. |
| **Dockerfile** | Full control (Python ADK, custom entrypoints) |
| **Docker Compose** | Multi-container (Supabase stack, etc.) |
| **Static** | Pre-built assets + Nginx |

**Docker Image is not a build pack.** Deploying a prebuilt registry image is a separate resource type, and an existing git-sourced app can't be switched to it in place (you'd recreate the app: env, domains, scheduled tasks). To pull a CI-built image without recreating the app, point the app's Dockerfile Location at a one-line `FROM <registry>/<image>:<tag>` Dockerfile — the box "build" becomes a pull.

## Git deploy flow

1. Connect GitHub/GitLab/Gitea app or deploy key
2. Push to branch → webhook → build → deploy
3. PR preview deployments optional per app

**Redeploy at an unchanged commit can skip the build.** If the commit and build config are unchanged and Coolify already has an image for that app+SHA, a plain Redeploy reuses it ("No build configuration changed & image found … Build step skipped"). When the point is to pick up a new base or registry image, use **Force Rebuild** (next to Redeploy).

**Heavy images: build in CI, pull on the box.** `pip install`/`npm ci` of large dependency trees on a small app server contends with live traffic and risks OOM. Build once in GitHub Actions, push to a registry (e.g. GHCR), have CI call Coolify's deploy API to queue the redeploy, and let the app pull. Have CI fail loudly on a 401/403 from the deploy API, since an expired or under-scoped token never fixes itself. Add a drift check that compares the running build with the branch head, because a queued redeploy can still fail to land.

## Scheduled tasks (cron)

Coolify native cron for marketing jobs, reconcilers, queue drainers — prefer over OS cron for visibility. Use [supported cron syntax](https://coolify.io/docs/knowledge-base/supported-cron-syntax) from docs.

## API + MCP

Coolify exposes REST API (Bearer token) and an MCP server for read-only infra visibility — useful for agent debugging.

## Health checks

Configure in UI or Dockerfile `HEALTHCHECK` — required for Traefik routing and rolling updates. 502/503 often = wrong port or app listening on `127.0.0.1` only.

## References

- [Coolify introduction](https://coolify.io/docs/get-started/introduction)
- [Servers](https://coolify.io/docs/knowledge-base/server/introduction)
- [Health checks](https://coolify.io/docs/knowledge-base/health-checks)
