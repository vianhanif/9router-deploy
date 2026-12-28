# 9router-deploy

Deployment stack for [9router](https://github.com/lobehub/lobe-chat), an LLM gateway and chat interface. This repository provides Docker Compose configuration for self-hosting 9router with Cloudflare Tunnel ingress and automated CI/CD deploys to a Tencent Cloud VPS.

## Architecture

```mermaid
flowchart LR
    subgraph Internet
        User([User])
    end
    subgraph Cloudflare
        CF[Cloudflare Edge]
        T[Tunnel]
    end
    subgraph Docker["Docker Compose Stack"]
        cloudflared[cloudflared]
        caddy[Caddy]
        api[9router-api :20127]
        dashboard[9router :20128]
    end
    subgraph Storage
        DB[(SQLite)]
    end

    User --> CF --> T --> cloudflared --> caddy
    caddy --> api
    caddy --> dashboard
    api --> DB
    dashboard --> DB
```

**Traffic flow:** User → Cloudflare Edge → Cloudflare Tunnel → `cloudflared` → `caddy` (reverse proxy) → `9router-api` / `9router`.

TLS is terminated at the Cloudflare edge; Caddy inside the stack receives plain HTTP from the tunnel and routes by hostname.

> [!IMPORTANT]
> **The `cloudflared` service is REQUIRED — do not retire it.**
> Public `https://9router.vianhanif.link` is served exclusively through the Cloudflare Tunnel (`9router-tencent`) → `http://caddy:80` → `9router-api`. Non-browser clients such as Warp reject private/CGNAT/tailnet IPs, so the public endpoint must stay reachable over the public internet via the Tunnel. The tailnet path (see [Tailnet-only custom domains](#tailnet-only-custom-domains-tls)) remains for `opencode`/dashboard access, but it does **not** replace the Tunnel for the public API. Removing the `cloudflared` service or the deploy smoke gate that checks it will break Warp and public API consumers.

## Infrastructure

### Deployment host layout

The stack deploys to `/opt/9router` on the VPS:

```
/opt/9router
├── docker-compose.yml          # Production stack (pulls images from GHCR)
├── proxy/Caddyfile             # Reverse proxy config
├── src/9router/Dockerfile      # Dashboard image build (manual-rebuild fallback)
├── src/9router-api/Dockerfile  # API image build (manual-rebuild fallback)
├── env/                        # Per-service env files (never committed)
├── cloudflared/                # Tunnel credentials JSON + config
└── data/                       # Shared SQLite data + home volumes
```

> Production images are built on GitHub runners and pulled from GHCR; the Dockerfiles on the host are unused for the production path and retained only for manual rebuilds.

### Services

| Service | Port | Description |
|---------|------|-------------|
| `9router` | 20128 | Next.js dashboard UI (profile-gated, optional) |
| `9router-api` | 20127 | Express LLM proxy API |
| `caddy` | 80 | Reverse proxy (plain HTTP, TLS at Cloudflare edge) |
| `cloudflared` | — | Cloudflare Tunnel connector — **required** for public `9router.vianhanif.link` |

All services share the `9router-net` bridge network. The VPS exposes no public app ports — ingress is exclusively via the Cloudflare Tunnel.

### Routing (Caddy)

`cloudflared` forwards tunneled requests to `caddy:80`; Caddy routes by hostname:

- `dashboard.example.com` → `9router:20128`
- `api.example.com` → `9router-api:20127`

### Data persistence

`9router` and `9router-api` share storage via bind mounts:

- `./data/9router:/app/data` — shared SQLite database
- `./data-home/9router-home:/app/data-home` — shared home volume

## Setup

### Prerequisites

- Docker & Docker Compose v2+
- Cloudflare account with Zero Trust (free tier works)
- A domain managed by Cloudflare
- (For CI/CD) A VPS reachable over SSH, e.g. Tencent Cloud

### 1. Clone and prepare env files

```bash
git clone https://github.com/your-org/9router-deploy.git
cd 9router-deploy

mkdir -p env data/9router data-home/9router-home
cp env/9router.env.example env/9router.env
cp env/9router-api.env.example env/9router-api.env
# Create env/caddy.env and env/cloudflared.env manually (see below)
```

Set `JWT_SECRET` to the same value in both `env/9router.env` and `env/9router-api.env`.

### 2. Run locally (no tunnel)

```bash
docker compose -f docker-compose.yml -f docker-compose.local.yml --profile dashboard up -d
```

Access locally:
- API: `http://localhost:20127/api/health`
- Dashboard: `http://localhost:20128`

The local override keeps `caddy` and `cloudflared` stopped; only `9router` and `9router-api` run.

### 3. Cloudflare Tunnel and DNS guide

1. In the Cloudflare dashboard, go to **Zero Trust → Networks → Tunnels** and **Create a tunnel**. Pick the **Cloudflared** connector type.
2. Name the tunnel (e.g. `9router-prod`) and copy its token into `env/cloudflared.env`:

```bash
TUNNEL_TOKEN=<paste-cloudflare-tunnel-token-here>
```

3. Configure public hostnames pointing to the Caddy service:

| Public hostname | Service |
|-----------------|---------|
| `dashboard.example.com` | `http://caddy:80` |
| `api.example.com` | `http://caddy:80` |

4. Match the hostnames in `env/caddy.env`:

```bash
SITE_DASHBOARD=dashboard.example.com
SITE_API=api.example.com
```

5. Cloudflare creates the DNS CNAME records automatically (`<tunnel-id>.cfargotunnel.com`). To add them manually:

```bash
dashboard.example.com  CNAME  <tunnel-id>.cfargotunnel.com
api.example.com        CNAME  <tunnel-id>.cfargotunnel.com
```

6. Verify the tunnel status is **Healthy** in the Zero Trust dashboard, then deploy.

> Never commit tunnel credentials — `env/*.env` and `cloudflared/*.json` are gitignored, and the credentials JSON should be mode `600` on the server.

## Deployment

### Manual (production, with tunnel)

Production images are prebuilt on GitHub runners and published to (private) GHCR:

```bash
docker login ghcr.io -u vianhanif --password-stdin   # token with read:packages
docker compose --profile dashboard pull 9router 9router-api
docker compose --profile dashboard up -d
docker compose ps
```

For local development from source, use the local override (builds instead of pulling):

```bash
docker compose -f docker-compose.yml -f docker-compose.local.yml --profile dashboard up -d
```

### CI/CD with GitHub Actions

The workflow `.github/workflows/deploy.yml` deploys on:
- push to `master`
- manual `workflow_dispatch` (with optional `ninerouter_branch` / `api_branch` inputs)
- `repository_dispatch` of type `deploy`

**Required repository secrets** (GitHub → Settings → Secrets and variables → Actions):

| Secret | Description |
|--------|-------------|
| `TENCENT_HOST` | Deployment server hostname/IP. **Must be the tailnet IP `100.90.85.116`** — the box's `ufw` allows `22/tcp` only from `100.64.0.0/10`, so the public IP times out (`dial tcp ...:22: i/o timeout`) |
| `TENCENT_USER` | SSH username |
| `TENCENT_SSH_KEY` | SSH private key for deployment |
| `GHCR_PULL_TOKEN` | Classic PAT with `read:packages`. The GHCR packages are **public**, so anonymous pulls also work; the token is kept as a defensive fallback if visibility is ever flipped to private. The step fails loudly when the secret is empty |
| `TS_AUTHKEY` | Tailscale auth key **tagged `tag:ci`**, ephemeral + reusable, used by the `Join tailnet` step so the GitHub-hosted runner can reach the box over the tailnet. Requires the tag in the ACL `tagOwners` and an ssh grant `tag:ci -> 100.90.85.116:22`. An OAuth client (`TS_OAUTH_CLIENT_ID` + `TS_OAUTH_SECRET`) is the documented alternative — see the step comment |

Images are built on GitHub-hosted runners and pushed to the **public** GitHub Container Registry (`ghcr.io/vianhanif/9router-deploy/{9router,9router-api}`), not on the VPS. Public visibility makes storage and egress free. The workflow job carries an explicit `permissions:` block (`contents: read`, `packages: write`, `actions: write`) because the repository's default workflow-token permission is read-only.

**Pipeline steps:**

0. **Join tailnet** — `tailscale/github-action@v3` puts the runner on the tailnet (`TS_AUTHKEY`, `tag:ci`) so its SSH reaches the box, whose `ufw` is tailnet-only. Without it the first SCP/SSH step fails with `dial tcp ...:22: i/o timeout`.
1. **Resolve source SHAs** — resolves the `9router` / `9router-api` refs to commit SHAs. Accepts a branch, a **tag**, or a literal 40-char SHA. `repository_dispatch` (and a blank `workflow_dispatch`) falls back to the **pinned release** (`PIN_9ROUTER` / `PIN_9ROUTER_API`, currently `v0.5.104`). Annotated tags are peeled (`^{}`) to the commit, since the image build cannot check out a tag object.
2. **Build & push** — `docker/build-push-action` builds `9router` and `9router-api` on the runner, pushing `:latest` plus a `:sha-<sha>` audit tag to GHCR. Build cache is read-only (`cache-from: type=gha`); `cache-to` was removed after it failed at the 10 GB cache quota.
3. **Sync config** — copies `docker-compose.yml`, `proxy/Caddyfile`, and both Dockerfiles to `/opt/9router` via SCP (the Dockerfiles stay on the host for the manual-rebuild fallback).
4. **Login to GHCR** — the VPS authenticates with `GHCR_PULL_TOKEN` before any pull; the step fails loudly when the secret is empty, and the job logs out again at the end.
5. **Smoke test** — runs each new image on scratch ports (`20328`/`20327`) and verifies `/api/health` plus the `/v1/responses` route. It pulls the SHA-tagged refs, so the implicit pull does not disturb the running `:latest` that `:prev` is about to be captured from. The deploy aborts if any check fails.
6. **Switch** — tags the currently-running images as `:prev`, pulls the new images, then recreates the stack (`--force-recreate`) and verifies the production containers.
7. **Prune** — removes `:prev` images, stale `:sha-*` tags from earlier deploys, dangling images, and build cache (only after the rollback step, so a failed deploy still finds its rollback image).

**Rollback:** if any step after the smoke test fails, the `rollback` step restores `:prev` → `:latest` and recreates the stack. This works purely from images already present on the VPS, so it needs neither registry access nor a rebuild.

### Supporting workflows

| Workflow | Trigger | Purpose |
|---|---|---|
| `build-test.yml` | `workflow_dispatch`, push (paths `src/**`, `docker-compose*.yml`, workflows) | Builds both images on a runner, pushes the test tags `:test-ghcr-<sha>` / `:test-ghcr`, and boot-checks them on the runner — no VPS contact, no production impact |
| `ghcr-pull-test.yml` | `workflow_dispatch`, push (path: itself) | Pulls the `:test-ghcr` images on the VPS, reports disk usage before/after, then removes them again |
| `cleanup-ghcr-tags.yml` | `schedule` (daily), `workflow_dispatch` (`retention_days` override) | Deletes stale `sha-*` / `test-*` / untagged package versions older than `RETENTION_DAYS` (2), keeping at least `KEEP_NEWEST` (2); `latest`, `prev` and `pr-*` are never deleted. Schedules only run from the default branch |

### Preview deployments (non-master branches)

`.github/workflows/preview.yml` spins up an **isolated** stack so a branch can be tested on its own hostnames without touching production.

| | Production | Preview |
|---|---|---|
| Compose project | `9router` | `9router-preview` |
| Compose file | `docker-compose.yml` | `docker-compose.preview.yml` |
| Caddyfile | `proxy/Caddyfile` | `proxy/Caddyfile.preview` |
| Containers | `9router`, `9router-api`, `caddy` | `9router-test`, `9router-api-test`, `caddy-test` |
| Data | `./data/9router` | `./data-preview/9router` |
| Hostnames | `9router.vianhanif.link`, `9router-dashboard.vianhanif.link` | `9router-test.vianhanif.link`, `9router-dashboard-test.vianhanif.link` |

**Triggers:** `workflow_dispatch` or `repository_dispatch` of type `preview`.

**Inputs:**

| Input | Values | Notes |
|---|---|---|
| `branch` | branch name or 40-char SHA | source for **both** 9router and 9router-api builds |
| `type` | `select` \| `dashboard` \| `api` \| `both` | `select` + non-master is a hard failure; `select` + `master` resolves to `both` |
| `action` | `deploy` \| `teardown` | teardown runs `docker compose ... down -v` |

**Data seeding:** on the first deploy, `./data/9router` is copied to `./data-preview/9router` with `rsync`. The preview then owns its copy and never writes back to production data.

**Networking:** `caddy-test` joins the production Docker network (`9router_9router-net`) as an external network so the already-running `cloudflared` can reach it, while the preview containers themselves stay on their own `9router-preview-net`.

**Prerequisite — Cloudflare ingress (manual, one-time):** the tunnel is token-managed, so ingress rules live in the Cloudflare Zero Trust dashboard, not in this repo. Add two public hostnames pointing at the same origin service:

```
9router-test.vianhanif.link            ->  http://caddy-test:80
9router-dashboard-test.vianhanif.link  ->  http://caddy-test:80
```

**No rollback:** a broken preview is torn down, not rolled back. The workflow has no `:prev` snapshot logic.

**Concurrency:** the preview lock (`preview-9router-deploy`) is separate from the production lock (`deploy-9router`), so the two pipelines never block each other.

## Tailnet-only custom domains (TLS)

`docker-compose.tailnet.yml` runs a separate `caddy-tailnet` container that
serves valid Let's Encrypt certificates for three hostnames, reachable **only
inside the Tailscale tailnet**:

| Hostname | Upstream |
|---|---|
| `opencode.vianhanif.link` | `opencode:4096` (opencode container, shared network) |
| `9router.vianhanif.link` | `9router-api:20127` |
| `dashboard.vianhanif.link` | `9router:20128` |

DNS is three **DNS-only A records** → `<TAILNET_IP>` (the Tailscale IP). That
is a CGNAT address, so public clients cannot reach it; only tailnet members can.
Certificates use **DNS-01** (`acme_dns cloudflare`), so no inbound public port
80/443 is required. The image is built from `caddy-tailnet/Dockerfile`
because stock Caddy has no Cloudflare DNS module.

`ports` pin `<TAILNET_IP>:443` on the host — never `0.0.0.0` or the public
interface. The stack is deliberately separate from `docker-compose.yml`, so the
production deploy pipeline never creates, parses, or restarts it.

`caddy-tailnet` joins two external networks: `9router_9router-net` (for
`9router-api`/`9router`) and `opencode-sandbox_opencode-net` (for `opencode`).
Both pre-exist on the box; the opencode host port is published only on
`127.0.0.1:4096`, so the upstream is reached by container name over the shared
network, not through a host gateway.

**Prerequisites (box):** `env/caddy-tailnet.env` with `CF_API_TOKEN` (Cloudflare
token scoped to `vianhanif.link` → Zone.DNS.Edit) and `ACME_EMAIL`; tailnet ACL
allowing `443` (TCP + UDP for HTTP/3) to the box. See
`env/caddy-tailnet.env.example`.

**Cut over from `tailscale serve` (when ready to deploy):**

```bash
cd /opt/9router
tailscale serve status > /tmp/tailscale-serve.before   # rollback record
tailscale serve reset                                  # free tailnet :443
docker compose -f docker-compose.tailnet.yml up -d --build
curl -fsS https://dashboard.vianhanif.link/api/health  # verify from a tailnet client
```

**Rollback:**

```bash
docker compose -f docker-compose.tailnet.yml down
# Re-run the exact `tailscale serve` command(s) captured in the status output
# above (it shows the mode/port -> target), restoring the previous ingress.
```

## Environment Variables

### 9router.env

| Variable | Description | Example |
|----------|-------------|--------|
| `BASE_URL` | Public URL of the dashboard | `https://dashboard.example.com` |
| `CLOUD_URL` | Cloud/sync URL (usually same as BASE_URL) | `https://dashboard.example.com` |
| `JWT_SECRET` | Secret for JWT signing (must match 9router-api) | `<random-string>` |
| `DATA_DIR` | Data directory path inside container | `/app/data` |
| `PORT` | HTTP port | `20128` |
| `NODE_ENV` | Environment mode | `production` |

### 9router-api.env

| Variable | Description | Example |
|----------|-------------|--------|
| `PORT` | HTTP port | `20127` |
| `NODE_ENV` | Environment mode | `production` |
| `NINEROUTER_HOME` | Path to 9router source | `/app/9router` |
| `DATA_DIR` | Data directory path inside container | `/app/data` |
| `BASE_URL` | Public URL | `https://dashboard.example.com` |
| `CLOUD_URL` | Cloud/sync URL | `https://dashboard.example.com` |
| `JWT_SECRET` | Secret for JWT signing (must match 9router) | `<random-string>` |

### caddy.env

| Variable | Description | Example |
|----------|-------------|--------|
| `SITE_DASHBOARD` | Hostname for dashboard | `dashboard.example.com` |
| `SITE_API` | Hostname for API | `api.example.com` |

### cloudflared.env

| Variable | Description |
|----------|-------------|
| `TUNNEL_TOKEN` | Cloudflare Tunnel token from Zero Trust dashboard |

## Repository Structure

```
├── docker-compose.yml          # Production stack
├── docker-compose.local.yml    # Local dev overrides
├── .env.example                # Environment template
├── env/                        # Per-service env files (gitignored)
│   ├── 9router.env.example
│   └── 9router-api.env.example
├── proxy/
│   └── Caddyfile               # Reverse proxy config
├── cloudflared/
│   └── config.yml.example      # Tunnel config template
├── src/
│   ├── 9router/                # Dashboard source
│   └── 9router-api/            # API source
└── .github/workflows/
    ├── deploy.yml              # CI/CD workflow (build in Actions, pull on VPS)
    ├── build-test.yml          # Runner build + boot-check (no VPS)
    ├── ghcr-pull-test.yml      # VPS pull test for the GHCR images
    ├── preview.yml             # Preview stacks for non-master branches
    └── cleanup-ghcr-tags.yml   # Monthly GHCR tag retention
```

## Security

- Never commit real secrets: `.env`, `env/*.env`, and `cloudflared/*.json` are gitignored.
- The CI/CD pipeline reads credentials exclusively from GitHub Actions secrets (`TENCENT_HOST`, `TENCENT_USER`, `TENCENT_SSH_KEY`, `GHCR_PULL_TOKEN`).
- Production images live in **private** GHCR packages, so the VPS must authenticate to pull them (`GHCR_PULL_TOKEN`, a classic PAT with `read:packages` — pull-only, never push). The VPS logs out at the end of every deploy.
- Keep tunnel credentials mode `600` on the server.
- This repository contains no real secrets; all examples use placeholder values.

## License

MIT
