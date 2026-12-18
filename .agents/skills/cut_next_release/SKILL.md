---
name: cut_next_release
description: >-
  When two or more feature/{n}-{slug} cards wait in next-release, ask the human
  to cut release/{MM.DD}, UAT-smoke the combined release, then land Production
  main (Prod smoke) and only then Local main. Single-feature lands skip this
  skill — see single-vs-batch-production-land.md and deploy_environment_feature.
---

# Cut next_release → release/{fecha} → Production + Local main

## Language

English only under `RepuestosRodieja_Deployment/.agents/`.

## When

- Board column **`9. next-release`** has **≥2** unified **`feature/{n}-{slug}`** cards, **or** the post-`qa-uat` count of ready features is **≥2** (this feature + queue + other UAT-green `feature/{}`) — see **decision gate** in `single-vs-batch-production-land.md`
- Their product tickets are already in **`done`**
- Never auto-cut: **ask the human** first

**Do not use this skill until the human chose hold/batch** after UAT (or already has ≥2 cards in `next-release` and asks to cut). Empty **`9. NEXT-RELEASE` (`0`)** after UAT → still **ask** ship-alone vs hold; ship-alone uses `deploy_environment_feature`, not this skill.

## Board place (batch only)

`qa-uat` (per feature) → `done` (tickets) → **`next-release`** → human OK cut → **`release/{MM.DD}`** → board **`release-uat`** (guided human smoke) → pre-land backup → **`production`** (Prod `main`) → Prod smoke → **then** Local `main` → **`completed`** → **`summarize`**

## Flow

1. **Recount** ready features: cards in **`next-release`** + any other UAT-green `feature/{n}-{slug}` still waiting. If total **&lt; 2**, stop and use single-feature land instead.
2. Ask the human (one short paragraph) whether to cut `release/{MM.DD}` now; **list every queued `feature/{}`**.
3. If no — leave them in `next-release` (if a new card just parked, ensure **`next_release_push_handoff`** offer already happened or ask now).
4. If yes — **every** waiting Local `feature/{n}-{slug}` must be al día: `git merge --no-ff origin/main` on each. **Docs-only + no conflicts** → no per-feature Local/UAT re-smoke. **Product** (or product-path conflicts) → Local smoke (+ UAT if past UAT), then refresh **`features/development|stage|UAT`**. Do **not** merge Local `main` into the Prod repo. Optionally merge Prod `origin/main` into env lines first (protected files win). Spec: `sync-main-into-open-work.md` (**Before cutting** / **No loop**). Then create `release/{MM.DD}` **from current Production `main`**, merge those feature tips **serially**, `RELEASE.NOTES`, push. Combined board **`release-uat`** still always runs for the train. Before cutting on a stale machine: **`next_release_pull_sync`**. `verify-env-protected.mjs` on touched envs.
5. **Hard gate — `release-uat` (before Production `main`):** put the **combined** release tip on `features/UAT` (preserve UAT protected configs). Move **all** batch feature cards `next-release` → **`release-uat`**. Run skill **`release_uat_smoke`**: build per-feature walkthrough, dedupe overlapping steps, guide human one action per message on Local UAT (`4. UAT`, 8089/5176). Per-feature `qa-uat` earlier does **not** replace this. Do **not** merge Production `main` or start EC2 until the human approves. Never `next-release` → `production`. Spec: `release-uat-smoke.md`. Before Prod land: `verify-prod-land-ready.mjs --mode batch --ids …` + `verify-env-protected.mjs --env production` (exit 0) — `prod-land-board-gate.md`.
6. **Pre-land DB backup** (`production_db_export_gui` + `production-pre-land-db-backup.md`).
7. After release UAT OK: cards already moving to **`production`** via `release_uat_smoke`; land **`release/{MM.DD}`** → Production `main` (not individual features); human EC2/DDL/smoke — **one action + effect/risk per message** (`human-smoke-instructions.md`).
8. **Only after Production smoke OK:** same release **contents** → Local `main` → push → `land.json` → delete ephemeral Local `feature/*` — `production-smoke-before-local-main.md` + `local-prod-product-parity.md` + `delete-ephemeral-feature-after-land.md`. **Never** merge Local `main` when cutting or when landing Prod. Local is a **different GitHub repo** — do not expect `git merge release/{MM.DD}` there unless that branch was also pushed to `repuestosRodieja_Local`; apply the product tip (keep Local protected props).
9. Feature cards → **`completed`** → epic **`summarize`**. Mark any open **feature-card** checklist items so epic % hits **100%** (column alone ≠ 100% if Implement/Verify are still unchecked — `promote-unified-feature.md`). Then `local_main_handoff` for leftover docs. Docker refresh from GUI export.

## Non-negotiables

- `next-release` = **batch queue only** (≥2 features), never tickets; UI `0` means empty — not “cut a release anyway”
- What lands on Production `main` and Local `main` is the **release**, not separate feature pushes
- **Board `release-uat` + guided smoke before Prod `main`** — mandatory for every `release/{MM.DD}` (ship-alone skips this skill/column)
- **Local `main` only after Prod smoke OK** — never at cut time / never with the Prod land
- Dev/Stage/UAT keep accumulating features on `features/*` with conflict resolution
- Do not skip Production smoke or post-land DB refresh
- Preserve protected env files
- Pre-land backup before risky land/restart
