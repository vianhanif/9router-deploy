# 20261229-ROUTER-021 — Tailnet-only custom domains with valid TLS

**Status:** PR open, not deployed.
**Scope:** add a tailnet-bound Caddy front door (DNS-01) + validate workflow;
create 3 DNS-only A records. No live containers touched.

## What changed

- `docker-compose.tailnet.yml` — separate `caddy-tailnet` service, isolated
  from `docker-compose.yml` so the production deploy pipeline never parses or
  recreates it. Joins `9router_9router-net` (external) + `opencode-sandbox_opencode-net`
  (external); `ports` pin `100.90.85.116:443` on the host (never `0.0.0.0`).
- `caddy-tailnet/Dockerfile` — Caddy + `caddy-dns/cloudflare` (stock caddy
  has no DNS module).
- `proxy/Caddyfile.tailnet` — `acme_dns cloudflare` (DNS-01); routes
  `opencode`→`opencode:4096` (shared network; host port is 127.0.0.1-only),
  `9router`→`9router-api:20127`, `dashboard`→`9router:20128`.
- `env/caddy-tailnet.env.example`, `.env.example`, README tailnet section.
- `.github/workflows/caddy-validate.yml` — PR/push validation builds the image
  and runs `caddy validate` on both Caddyfiles.

## DNS

Three DNS-only A records → `100.90.85.116` (CGNAT, tailnet-only): see report
for record IDs.

## Assumptions / to set

- `env/caddy-tailnet.env` on the box: `CF_API_TOKEN` (Zone.DNS.Edit,
  `vianhanif.link`), `ACME_EMAIL`.
- External networks must pre-exist: `9router_9router-net` and
  `opencode-sandbox_opencode-net` (verified on box; opencode aliases `opencode`,
  container port `4096/tcp`, host publish `127.0.0.1:4096`).
- Tailnet ACL: allow `443` (TCP + UDP for HTTP/3) to the box. Not edited here.
- `tailscale serve` stays active until explicit cutover (`tailscale serve
  reset` first, then `docker compose -f docker-compose.tailnet.yml up -d --build`).

## Verification

- `caddy-validate` workflow (CI) parses both configs with the DNS module built.
- Local: compose/workflow YAML parsed with PyYAML (no local Docker daemon).
