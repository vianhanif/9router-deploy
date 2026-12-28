# 20261229-ROUTER-022 — Deploy runner joins the tailnet

**Status:** PR open, not deployed.
**Scope:** `.github/workflows/deploy.yml` + README only. No box changes, no ufw changes.

## Problem

Deploy run `52369304581` (and `52369106117` before it) failed at the very first
SSH step, `Sync deploy config`:

```
error copy file to dest: ***, error message: dial tcp ***:22: i/o timeout
```

The box's `ufw` was hardened to tailnet-only (`22/tcp ALLOW 100.64.0.0/10`,
`INPUT DROP`; user.rules mtime 2026-12-29T00:51 +08:00). GitHub-hosted runners
are not on the tailnet, so their packets to the public IP are dropped (timeout,
not refuse). Build & push succeeded; nothing on the VPS was touched.

## Fix

- Add `tailscale/github-action@v3` as the first step after checkout
  (`Join tailnet`): `authkey: ${{ secrets.TS_AUTHKEY }}`, `tags: tag:ci`,
  `version: latest`. OAuth-client inputs documented as the alternative in a
  comment.
- README: new `TS_AUTHKEY` required-secret row; `TENCENT_HOST` must be the
  tailnet IP `100.90.85.116` (public IP is ufw-blocked); pipeline step 0 note.

## Manual setup (outside this PR)

1. GitHub secret `TS_AUTHKEY` — Tailscale auth key tagged `tag:ci`,
   ephemeral + reusable (or `TS_OAUTH_CLIENT_ID` + `TS_OAUTH_SECRET`).
2. GitHub secret `TENCENT_HOST` = `100.90.85.116`.
3. Tailnet ACL: declare `tag:ci` in `tagOwners`; grant ssh `tag:ci` ->
   `100.90.85.116:22`.
4. Box `ufw` stays tailnet-only — no change.

## Rollback

Remove the `Join tailnet` step and revert the README rows, or re-open
`ufw allow 22/tcp` on the box (not recommended — undoes the hardening).
