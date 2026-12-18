# Production land ↔ board column gate

## Intent

Harness moves are **not** the same as `git merge` into Production `main`. Agents must not land Prod git (or start EC2 sync) while the feature card(s) are still in `qa-*` / `next-release` without the matching board path.

## Hard rule

**Before** merging Production `main` or guiding EC2 sync/rebuild/restart:

1. Move the board card(s) onto the land path (`production` for ship-alone; `release-uat` → then `production` for batch).
2. Run Local:

```bash
node .linear/scripts/verify-prod-land-ready.mjs --mode ship-alone --id <FEATURE_CARD_ID>
# or
node .linear/scripts/verify-prod-land-ready.mjs --mode batch --ids <ID1>,<ID2>
```

3. Exit **0** required. Exit **1** → **refuse** the Prod land; fix board first.

Also run protected-config check on the Production checkout (and the env just promoted) — `protected-env-config-check.md`.

## Expected columns

| Path | Card column before Prod `main` merge |
|------|--------------------------------------|
| Ship-alone | **`production`** (from `qa-uat` with `human-authorized: ship-alone — …`) |
| Batch | **`release-uat`** (smoke done / phrase ready) or already **`production`** after release UAT OK |

**Forbidden:** Prod `main` push while the land unit’s feature cards still sit in `next-release`, `qa-uat`, or earlier.

## What this does **not** replace

- Human ship-vs-batch ask (`single-vs-batch-production-land.md`)
- Human `release-uat` smoke (`release-uat-smoke.md`)
- Production smoke before Local `main` (`production-smoke-before-local-main.md`)

## Related

- Script: Local `.linear/scripts/verify-prod-land-ready.mjs`
- Skills: `deploy_environment_feature`, `cut_next_release`
