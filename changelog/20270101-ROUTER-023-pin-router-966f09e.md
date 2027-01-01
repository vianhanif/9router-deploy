# 20270101-ROUTER-023 — Pin 9router app to 966f09e (v0.6.13), fix app/api drift

**Status:** complete

## Why

`PIN_9ROUTER` was still `a98737e` (v0.6.5 merge) while `PIN_9ROUTER_API` was `cc4998c` (0.6.13)
and upstream shipped `v0.6.13`. Prod ran api 0.6.13 against app 0.6.5.

## Change

- `.github/workflows/deploy.yml`: `PIN_9ROUTER` `a98737e…` → `966f09ea16128d6f45fc61755c5fa6d426da0e0b`
  (`vianhanif/9router` master, PR #61, upstream v0.6.13 merge; fork `package.json` = 0.6.13)

## Notes

- App/api/upstream now all on 0.6.13.
- Deploy triggered by this push; SSH from runners uses the tailnet (see ROUTER-022).
