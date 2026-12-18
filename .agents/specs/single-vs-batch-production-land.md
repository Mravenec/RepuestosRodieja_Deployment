# Single feature land vs batch `next-release`

## Intent

Keep **Local `main`** and **Production `main`** product-aligned. Env lines (`features/development|stage|UAT`) absorb features one-by-one with conflict resolution; they are **not** required to match `main` history.

Board column **`9. next-release`** is the **batch queue** (dated `release/{MM.DD}`). It is **not** automatic. Agents **recommend** from a count; the **human chooses** ship-alone vs hold.

**UI:** private.board treats `next-release` as a **global** column (`board.global_columns` in Local `.linear/config.yaml`): opening any epic still shows **every** waiting `feature/{}` in column 9, with a left border / id tint from that epic’s `meta.color`. Disk layout remains per-epic; only the read API / UI merge is cross-epic.

## Mandatory decision gate (after every `qa-uat` OK)

**Hard stop.** After human **`qa-uat` OK**, agents **must not**:

- move the feature card to **`production`**
- push Production `main`
- start EC2 sync / rebuild / restart

…until the **human answers** the ship-vs-batch question in this conversation.

**Empty `9. NEXT-RELEASE` (`0`) does not mean auto-ship.** UAT smoke OK ≠ ship-alone OK. Counting informs a **recommendation** only.

### 1) Count (agent prep)

Sum **distinct** `feature/{n}-{slug}` cards (never product tickets) that are UAT-green and **not** yet on Production `main`:

1. **This** feature (just passed human `qa-uat`).
2. Every feature card already in board column **`9. next-release`**.
3. Every **other** Local `feature/{n}-{slug}` still UAT-green and waiting.

Ignore: tickets, env branches `features/*`, cards in `production` / `completed` / `summarize`, failed env QA.

### 2) Ask the human (required)

One short question, one paragraph — same pacing as other human gates (`.agents/specs/human-smoke-instructions.md`). Include `next-release=N; ready=M` and both options:

- **Ship alone now** → **`production`** as this `feature/{n}-{slug}` (path A).
- **Hold for batch** → **`9. next-release`**; later cut `release/{MM.DD}` (path B).

Example:

> next-release=0; ready=1 (`feature/4-dual-import-timezone`). ¿Mandamos **este feature solo** a Production, o lo **paramos en next-release** por si viene otro para un `release/{MM.DD}`?

**Wait** for the reply before any Prod land / EC2 step.

**Forbidden:** inventing `human-authorized` for production land; treating count=1 as authorization; pushing `main` because the queue was empty.

### Board harness phrases (required)

| Move | Required `--reason` substring |
|------|-------------------------------|
| `qa-uat` → `production` | `human-authorized: ship-alone — …` |
| `qa-uat` → `next-release` | `human-authorized: hold for next-release — …` (or `hold for batch`) |
| `next-release` → `qa-uat` (regret hold) | `human-authorized: regret hold — ship-alone now — …` |
| `release-uat` → `production` | `human-authorized: … release UAT OK — …` |

Generic `human-authorized` alone is **not** enough for those hops (`repuestos-pipeline.mjs`). **Never** `next-release` → `production` (even after regret — rewind to `qa-uat` first, then ship-alone).

| After human says… | Board for **this** card | Land unit | Skill |
|-------------------|-------------------------|-----------|--------|
| Ship alone | → **`production`** (skip `next-release` + `release-uat`) | That **`feature/{n}-{slug}`** | `deploy_environment_feature` |
| Hold for batch | → **`next-release`** | Later **`release/{MM.DD}`** | `cut_next_release` |
| Count ≥2 + batch | All ready → **`next-release`** | Later **`release/{MM.DD}`** | `cut_next_release` |
| **Regret hold** (“ship this one now”) | **`next-release` → `qa-uat`** (regret phrase) → then **`production`** (`ship-alone`) | That **`feature/{}`** | `deploy_environment_feature` |

### Regret hold (human changed their mind)

If the card is already in **`next-release`** and the human says to **ship alone now** (instead of waiting for a batch):

1. Confirm if other cards remain in `next-release` — shipping alone leaves them parked.
2. Move **`next-release` → `qa-uat`** with `--reason "human-authorized: regret hold — ship-alone now — …"`.
3. Then **`qa-uat` → `production`** with `--reason "human-authorized: ship-alone — …"` and continue path A (verify scripts, Prod land, Prod smoke, then Local `main`).
4. Do **not** invent regret/ship — only after the human’s clear order in-thread.

After **hold** and the card is in **`next-release`**: **ASK once** whether to push the save-handoff (Deployment `.agents` + Local board/harness) — skill **`next_release_push_handoff`**. Stale/other machines pull with **`next_release_pull_sync`**. Spec: `next-release-sync-handoff.md`.

If they say “ship this one” while others sit in `next-release` → clarify (alone leaves the queue behind), then use **Regret hold** if they confirm.

## Two Production paths

### A) Human chose ship-alone (`feature/{n}-{slug}`)

1. Tickets → **`done`** (if not already).
2. Feature card → **`production`** directly from `qa-uat` with `--reason "human-authorized: ship-alone — …"` — **do not** use `next-release` or **`release-uat`** (per-feature `qa-uat` already done).
3. Pre-land GUI DB backup when DDL / recommended always.
4. Run `verify-prod-land-ready.mjs --mode ship-alone` + `verify-env-protected.mjs --env production` (must exit 0) — `prod-land-board-gate.md` + `protected-env-config-check.md`.
5. Land **that `feature/{n}-{slug}`** into Production `main` (update `RELEASE.NOTES` per `release-notes-format.md`).
6. EC2 sync / DDL / rebuild / restart / **human Production smoke** (one step per message). FE-only may skip JAR rebuild — still **Prod smoke**.
7. **Only after Production smoke OK:** same unit → Local `main` → push → `land.json` → delete ephemeral `feature/*` — `production-smoke-before-local-main.md` + `delete-ephemeral-feature-after-land.md`.
8. Refresh four Docker DBs from Production dump (often after Prod smoke).
9. Feature → **`completed`** → epic **`summarize`**.

### B) Human chose hold / batch (`release/{MM.DD}`)

1. Each feature still walks Dev → Stage → UAT alone; env lines accumulate.
2. After UAT + **hold**: tickets → **`done`**; feature → **`next-release`** with `--reason "human-authorized: hold for next-release — …"`.
3. When the human is ready: cut **`release/{MM.DD}`**, merge waiting features serially, `RELEASE.NOTES` (`release-notes-format.md`), push the release branch.
4. **Hard gate — board `release-uat`:** sync tip to `features/UAT`, move all batch feature cards to **`release-uat`**, human guided smoke (`.agents/specs/release-uat-smoke.md`). Individual feature `qa-uat` does **not** skip this. Do **not** touch Production `main` / EC2 until approved. Never `next-release` → `production`.
5. Pre-land backup → run `verify-prod-land-ready.mjs --mode batch --ids …` + `verify-env-protected.mjs` → land **`release/{MM.DD}`** → Production `main` only.
6. EC2 / **Prod smoke** / Docker refresh.
7. **Only after Prod smoke OK:** same release → Local `main` → `land.json` → delete ephemeral `feature/*`. Never merge Local `main` at cut or at Prod land.
8. Feature cards → **`completed`** → summarize.

## What Dev / Stage / UAT do

| Line | Role |
|------|------|
| `features/development` | Accumulate features; agent smoke; keep env configs |
| `features/stage` | Same |
| `features/UAT` | Same + human `qa-uat` |

These lines diverge from `main` until a land. Conflict resolution happens here.

## `next-release` column meaning (board `9. NEXT-RELEASE`)

| Situation | Board |
|-----------|--------|
| Human said **ship alone** | → **`production`** (may skip column 9) |
| Human said **hold** / batch | → **`next-release`** until `release/{MM.DD}` |
| Column shows **`0`** | Empty queue — still **ask**; do not auto-ship |

Never invent `release/{MM.DD}` for a lone feature unless the human asks. Never put product tickets in `next-release`. Only UAT-green repaired tips — `env-qa-failure-recovery.md`.

## Local ↔ Production equality

| Unit on Production `main` | Unit on Local `main` |
|---------------------------|----------------------|
| `feature/{n}-{slug}` | Same `feature/{n}-{slug}` |
| `release/{MM.DD}` | Same release contents |

Protected files stay environment-specific. See `local-prod-product-parity.md`.

## Leftover `_linear/` on disk

Legacy cloud Linear (gitignored). Live board is **`.linear/`**. Do not commit `_linear/`.

## Related

- Skills: `cut_next_release` (batch) + `deploy_environment_feature` (single, after human ship-alone)
- Specs: `board-column-order.md`, `promote-unified-feature.md`, `human-smoke-instructions.md`
- Rules: Local `next-release.mdc`, `promote-unified-feature.mdc`, `human-smoke-instructions.mdc`
