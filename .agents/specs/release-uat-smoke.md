# Spec: `release-uat` column — batch release smoke (human-guided)

## Purpose

Board column **`10. release-uat`** sits **after** `9. next-release` and **before** `11. production`.

It is the visible gate for the **combined** `release/{MM.DD}` tip on Local UAT (`4. UAT/repuestosRodieja_UAT`, `features/UAT`). Per-feature `qa-uat` earlier does **not** replace this.

## Who uses it

| Path | Columns |
|------|---------|
| **Ship-alone** (one `feature/{}`, human chose ship after `qa-uat`) | `qa-uat` → **`production`** — **skip** `next-release` and **skip** `release-uat` |
| **Batch** (≥2 in queue / human hold) | `next-release` → cut `release/{MM.DD}` → sync tip to `features/UAT` → **`release-uat`** (all batch feature cards) → human smoke → **`production`** |

Never cut a `release/{MM.DD}` for a lone feature. Never move product tickets into `release-uat`.

## Enter / leave

1. Human OK to cut; assemble `release/{MM.DD}`; push; put product tip on `features/UAT` (keep UAT protected configs).
2. Move **every** batch `feature/{n}-{slug}` card from `next-release` → `release-uat`.
3. Agent builds a walkthrough (below); guides the human **one action per message**.
4. After human approves the **whole** batch tip: move cards `release-uat` → `production` with  
   `--reason "human-authorized: … release UAT OK — …"`.
5. Harness **blocks** `next-release` → `production` (must not skip this column on the batch path).

## Walkthrough algorithm (agent)

At cut / enter `release-uat`, build an ordered smoke script:

1. List every `feature/{n}-{slug}` in the release.
2. For each feature, read board **Objetivo**, **Evidence**, **History**, living summary, and `RELEASE.NOTES` → derive **what changed** → **concrete UAT checks** (URLs / clicks on `http://localhost:5176…`, backend `8089`).
3. **Dedupe:** if one UI path proves several features, keep **one** step and note which feature IDs it covers.
4. Present steps to the human **one at a time** (`.agents/specs/human-smoke-instructions.md`): one short paragraph + one fenced `Open this URL:` / `Click:`.
5. Wait for the human reply before the next step.
6. Agent does **not** drive the browser for this gate unless the human asks.

## Failure

If release UAT fails: strip / repair per `.agents/specs/env-qa-failure-recovery.md`. Do not land Production `main` or start EC2. Do not leave a broken tip in `next-release` / `release-uat` as “ready”.

## Checklist

Feature-card env item **7** — `Batch release UAT OK (or skipped — ship-alone)` — marks when entering **`production`** (batch after release-uat, or ship-alone skip). See `feature-card-env-checklist.md`.

## Related

- Skill: `release_uat_smoke`, `cut_next_release`
- Specs: `release-uat-smoke-before-prod.md`, `single-vs-batch-production-land.md`, `human-smoke-instructions.md`, `board-column-order.md`
