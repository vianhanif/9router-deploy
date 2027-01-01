# 20270101-ROUTER-024 — Pin 9router-api to 0a9bb9e (build fix for 9router v0.6.13)

**Status:** complete

## Why

Deploy run `53159175234` (after ROUTER-023 pinned 9router app to 966f09e / v0.6.13) failed at
`Build & push 9router-api`:

```
✘ [ERROR] No matching export in "../9router/src/lib/headroom/detect.js" for import "DEFAULT_HEADROOM_URL"
```

In v0.6.13 `DEFAULT_HEADROOM_URL` moved from `src/lib/headroom/detect.js` to
`src/lib/db/repos/settingsRepo.js`. `PIN_9ROUTER_API` `cc4998c` still imported the old path.

## Change

- `.github/workflows/deploy.yml`: `PIN_9ROUTER_API` `cc4998c…` → `0a9bb9e31ef6d55e8b329c69570a88f5131c5768`
  (`vianhanif/9router-api` master: PR #23 version sync 0.6.13, PR #24 headroom export fix,
  PR #25 externalize undici; `package.json` = 0.6.13)

## Notes

- Previous deploy rolled back cleanly; prod stayed on api 0.6.13 / app 0.6.5.
- This pin bump triggers the deploy; verify 9router image also builds against 0.6.13.
