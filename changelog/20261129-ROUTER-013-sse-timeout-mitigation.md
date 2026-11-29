# SSE timeout hardening — recurring 524s

**Date:** 2026-11-29
**Type:** ops / config (no app code)
**Related:** 9router v0.5.123 (prod), incident check of recurring Cloudflare 524s

## Symptom

Cloudflare 524s on `https://9router.vianhanif.link/v1/responses`, increasing frequency.
Edge cancels concentrated 2026-11-29 01:00–02:00 (20 + 22), vs 2–8/hour in prior days.
24h: 2,518 POST / 2,434 DONE — 84 requests never completed.

## Findings

| Check | Result |
|---|---|
| Origin errors | 37 `ttft_timeout` in 3d (503 from 30s `handleChat` guard, retried once) |
| Longest completed request | 94.3s, p99 ≈ 48s — 6s under Cloudflare's 100s ceiling |
| Traffic | 85% `byte-vian` 550k-token `THINK:high`; volume doubled Nov 27→28 |
| Origin stream shape | continuous, max chunk gap 0.99s (1.0 MB over 180s) |
| Container health | 0 restarts, no OOM, PSI 0.00 |
| Response headers | `content-encoding: gzip` on `text/event-stream` |
| Watchdogs | TTFT 60s, **stall 120s > Cloudflare 100s**, request-timeout 30s ×2 with retry |

## Changes

1. `proxy/Caddyfile`, `proxy/Caddyfile.preview` — removed `encode zstd gzip` from the API vhost.
   Compression buffers proxied event streams; Cloudflare sees a silent origin and cuts at 100s.
   Dashboard vhost keeps gzip (it serves the UI, not LLM streams).
2. `docker-compose.yml` + `docker-compose.preview.yml` — `SUPERVISED_TTFT_MS=45000`, `SUPERVISED_STALL_MS=85000`
   live in the compose `environment:` blocks so they ship with every deploy and survive VPS replacement.
   The stall window must stay below Cloudflare's 100s wall so the app reports a timeout instead of the edge.
   `env/9router-api.env.example` points here rather than duplicating the values (env files are not managed by the deploy workflow).

## Applied live

VPS `/opt/9router` on 2026-11-29 11:00 (+07): Caddyfile replaced (`caddy reload`), API env appended,
`docker compose up -d --force-recreate 9router-api`. Backups: `Caddyfile.bak-20261129-110036`, `9router-api.env.bak-20261129-110036`.

## Verification

- `caddy validate` → Valid configuration
- `/api/health` → `{"status":"ok","mode":"api-only","version":"0.5.123"}`
- `/v1/models` → 200 with auth
- `/v1/responses` stream → 200, `text/event-stream`, **no `content-encoding`**
- env in container → `SUPERVISED_TTFT_MS=45000 SUPERVISED_STALL_MS=85000`

## Not changed

- No per-model timeout tables — one global pair is safe for fast and reasoning models alike.
- No heartbeat injection in `supervisedExecutor.ts`; revisit only if 524s persist after this change.
- Cloudflare 524 counts per path still unmeasured (no zone API token); a Caddy access log is the next observability step.

## Rollback

Restore the `*.bak-20261129-110036` files and `docker compose up -d --force-recreate 9router-api`.
