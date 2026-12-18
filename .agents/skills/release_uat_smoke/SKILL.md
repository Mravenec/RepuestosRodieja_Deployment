---
name: release_uat_smoke
description: >-
  After cutting release/{MM.DD} and moving batch feature cards to board column
  release-uat, build a per-feature UAT smoke walkthrough on Local UAT (4. UAT /
  features/UAT), guide the human one action per message, dedupe overlapping
  steps, and only then move cards to production. Ship-alone features skip this
  skill. Use when cards are in release-uat or cut_next_release reaches the
  release UAT gate.
---

# Release-UAT guided smoke (batch only)

## Language

English only under `RepuestosRodieja_Deployment/.agents/`.

## When

- Board column **`10. release-uat`** holds the batch `feature/{n}-{slug}` cards
- `release/{MM.DD}` product tip is on Local **`features/UAT`** (`4. UAT`, ports **8089** / **5176**)
- **Not** for ship-alone (those go `qa-uat` → `production` and skip this column)

Canonical: `.agents/specs/release-uat-smoke.md` + `human-smoke-instructions.md`.

## Build the script

1. List every feature card in `release-uat` (and `RELEASE.NOTES` entries for this release).
2. For each `feature/{n}-{slug}`: read Objetivo, Evidence, History, living summary → write **what shipped** → **UAT checks** (URLs under `http://localhost:5176`, API on `8089` when needed).
3. **Dedupe:** if one screen proves multiple features, keep **one** step and name all covered feature IDs.
4. Order: shared login / shell health first if needed, then feature-specific checks.

## Guide the human

- **You do not** perform the smoke (no browser automation unless the human asks).
- **Exactly one** human action per message: short paragraph + one fence (`Open this URL:` / `Click:`).
- Wait for their reply before the next step.
- After the **last** step is OK, ask once for overall **release UAT OK**.

## On full OK

Move **every** batch feature card:

```bash
node scripts/board.mjs move <FEATURE_ID> production --agent <name> --force --reason "human-authorized: release UAT OK — <what they confirmed for release/{MM.DD}>"

Before Production `main` merge / EC2: run from Local
`node .linear/scripts/verify-prod-land-ready.mjs --mode batch --ids <ids>` and
`node .linear/scripts/verify-env-protected.mjs --env production` (exit 0). Specs: `prod-land-board-gate.md`, `protected-env-config-check.md`.
```

Then continue `cut_next_release` (pre-land backup → Prod land). Checklist item 7 auto-syncs on enter `production`.

## On fail

Stop. Follow `.agents/specs/env-qa-failure-recovery.md`. Do not push Production `main` / EC2.

## Related

- `cut_next_release`, `deploy_environment_feature`
- Specs: `release-uat-smoke.md`, `release-uat-smoke-before-prod.md`, `single-vs-batch-production-land.md`
