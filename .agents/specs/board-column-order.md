# Board column order (Rodieja pipeline)

## Product tickets vs feature card

| Who | Path |
|-----|------|
| Product tickets (DB/BE/FE/…) | `backlog` → `doing` → `testing` (AI) → **`local-ready`** (park; **no** human smoke) → after feature UAT → **`done`** |
| **`feature/{n}-{slug}` card** | Formed at integrate → **`smoke-local` (HUMAN)** → **`qa-development`** → **`qa-stage`** → **`qa-uat`** → then **either** **`production`** (ship-alone; skip next-release + release-uat) **or** **`next-release`** → **`release-uat` (HUMAN batch)** → **`production`** → **`completed`** → **`summarize`** |

**Integrate when all product tickets are `local-ready`.** Then **one** human Local smoke on the **integrated** feature (`_epic`). **Hard stop:** no `qa-development` / no merge into `features/*` until the human approves that smoke — `.agents/specs/feature-local-smoke-gate.md`.

## Full column list

| Order | Column | Actor | Notes |
|------:|--------|-------|-------|
| 0 | `backlog` | — | Unclaimed |
| 1 | `doing` | Agent | Ticket worktree only |
| 2 | `testing` | Agent | AI verify ticket |
| 3 | `smoke-local` | **Human** | **Feature card only** — Local smoke of integrated `feature/{}` |
| 4 | `local-ready` | — | Product tickets park here → **integrate**; feature card starts here after form |
| 5 | `qa-development` | Agent | Merge feature → `features/development` + smoke |
| 6 | `qa-stage` | Agent | Merge feature → `features/stage` + smoke |
| 7 | `qa-uat` | **Human** | Merge feature → `features/UAT` + smoke |
| 8 | `done` | — | Product tickets after feature UAT |
| 9 | `next-release` | Human | **Batch queue only.** After `qa-uat`, **count** + **ASK** ship-alone vs hold. **≥2** / hold → park here until cut `release/{MM.DD}`. Ship-alone **skips** this column. Never tickets. |
| 10 | `release-uat` | **Human** | **Batch only.** Combined `release/{MM.DD}` smoke on Local UAT. Ship-alone **skips**. Guided per-feature steps — `.agents/specs/release-uat-smoke.md` |
| 11 | `production` | **Human** | Lone `feature/{}` **or** batched `release/{MM.DD}` land + smoke |
| 12 | `completed` | — | Landed on Prod + Local `main` |
| 13 | `summarize` | Agent/human | Epic wrap-up |

## Agent rules

1. **`doing` requires a ticket worktree:** after `claim`, run `worktree-add` and edit only `.worktrees/{n}-{slug}/{ISSUE_ID}` — `.agents/specs/ticket-worktrees-required.md`.
2. **`worktree-finish` → `local-ready`** for product tickets. Never send product tickets to `smoke-local`.
3. Never put product tickets in `qa-*`, `next-release`, or `release-uat`.
4. Never start `qa-development` / touch Dev without integrated **`feature/{n}-{slug}`** (tickets pruned) **and** a **human approve** of Local feature smoke on `_epic` — `feature-local-smoke-gate.md`.
5. After every `qa-uat` OK: **count**, then **ASK the human** ship-alone vs **`next-release`** (`.agents/specs/single-vs-batch-production-land.md`). **Wait.** Empty column 9 ≠ auto-ship. No Prod `main` / EC2 until they answer.
6. Ship-alone: `qa-uat` → `production` with `--reason "human-authorized: ship-alone — …"` (skip `next-release` and `release-uat`). Hold: `qa-uat` → `next-release` with `hold for next-release` / `hold for batch`. Batch: never `next-release` → `production` without `release-uat`. Before Prod git land: `verify-prod-land-ready.mjs` + `verify-env-protected.mjs`.
7. Never invent `release/{MM.DD}` or force a lone feature into the queue unless the human holds. Never auto-ship because count was 1.
8. Never `--force` past `smoke-local` / `qa-uat` / `release-uat` / `production` without `human-authorized` **and** a real human approve in-thread. **Never invent** `human-authorized` for Local feature smoke or release UAT.
9. Move one column at a time on the card that owns that path.
10. Human columns: **exactly one action + one short paragraph per message** — `.agents/specs/human-smoke-instructions.md`.

**Feature-card checklist:** `feature/{n}-{slug}` cards use the env milestone checklist (incl. ship-vs-batch + batch release-uat); `board.mjs move` auto-syncs marks — `.agents/specs/feature-card-env-checklist.md`. Product tickets keep Implement / Verify.

Enforced by `.linear/harness/repuestos-pipeline.mjs` + this spec / `promote-unified-feature.md` / `feature-local-smoke-gate.md` / `single-vs-batch-production-land.md` / `release-uat-smoke.md` / `ticket-worktrees-required.md` / `feature-card-env-checklist.md`.
