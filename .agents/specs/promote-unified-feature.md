# Spec: promote the unified `feature/{n}-{slug}`, not ticket branches

## Board column order (mandatory — never skip)

**Product tickets** (`ROD-n-*` roles database/backend/frontend/…):

```
backlog → doing → testing (AI only)
  → local-ready   ← park here; NO human smoke per ticket
```

Agents implement on **`ticket/{n}-{slug}/{ID}`** worktrees. AI verifies in `testing`.  
**`worktree-finish` moves the ticket to `local-ready`** (not `smoke-local`, not `done`).

**When every product ticket is in `local-ready`:**

1. **`worktree-integrate`** → git branch **`feature/{n}-{slug}`** and **prune every `ticket/…` worktree + branch** (only `_epic` on `feature/{n}-{slug}` may remain).
2. Create / claim the board card titled **`feature/{n}-{slug}`** (orchestrator). That card alone walks Local smoke + environments.
3. **`worktree-push`** publishes the feature branch (and sweeps leftover ticket folders again).

**Gate before any env hop:** `git branch` / `git worktree list` must **not** show `ticket/{n}-{slug}/*`. Only `feature/{n}-{slug}` (and `_epic`) goes to Development / Stage / UAT. Never smoke or promote from ticket checkouts.

**Feature card** (after integrate + ticket prune):

```
local-ready (feature formed; tickets pruned)
  → smoke-local (HUMAN; once — smoke feature/{n}-{slug} on Local 8082/5173 from _epic)
  → qa-development (agent; merge into features/development + smoke)
  → qa-stage (agent; merge into features/stage + smoke)
  → qa-uat (HUMAN; merge into features/UAT + smoke)
  → product tickets → done
  → production (ship-alone; skip next-release + release-uat)
      OR next-release (batch) → release-uat (HUMAN guided) → production
  → completed → summarize
```


**Human Local smoke is only on the feature card**, after integrate, from **`_epic`** (8082/5173). Do **not** ask the human to smoke each ticket.

**Epic % / feature-card checklist:** private.board reaches **100%** only when every issue is in `summarize` **and** every checklist item is checked. **`feature/{n}-{slug}`** cards use the **env milestone checklist** (seven items); `board.mjs move` **auto-syncs** marks to the destination column — `.agents/specs/feature-card-env-checklist.md`. Do **not** create feature cards with ticket Implement/Verify. Product tickets keep Implement / Verify and mark them during ticket work.

### Hard stop (environments)

**Do not** move to `qa-development`, merge into `features/development|stage|UAT`, or touch Production until the human has **approved** that Local feature smoke **after** integrate.  
Pre-integrate exports on `ticket/…` **do not** satisfy this gate. Agents must **not** invent `human-authorized` to skip it.  
Canonical: `.agents/specs/feature-local-smoke-gate.md`.

**If Local/Prod `main` advances under an open feature:** merge the correct `main` into the open tip (`git merge --no-ff`), re-smoke Local, then refresh only env lines already reached — `.agents/specs/sync-main-into-open-work.md`.

After **`qa-uat` OK:**

- Product tickets → **`done`**
- **Mandatory count** + **ASK human** ship-alone vs **`next-release`** (`next-release=N; ready=M`). **Wait.** UI `0` ≠ auto-ship.
- Human **ship alone** → **`production`** (skip `next-release` / `release-uat`; `feature/{}` → Prod → Prod smoke → **then** Local `main`)
- Human **hold / batch** → **`next-release`** → cut `release/{MM.DD}` → **`release-uat`** (guided human smoke) → Prod → Prod smoke → **then** Local `main`

**Never** merge Local `main` before Production smoke OK — `.agents/specs/production-smoke-before-local-main.md`.

Canonical: `.agents/specs/single-vs-batch-production-land.md`.

## Steady state (normal epics)

1. Agents implement on **`ticket/{n}-{slug}/{ID}`** under Local — **required**. Flow: `claim` → `worktree-add` → code only in `.worktrees/{n}-{slug}/{ID}`. Hard gate: `.agents/specs/ticket-worktrees-required.md`.
2. **Forbidden while tickets are open:** product edits on `_epic`, premature `feature/{n}-{slug}`, jumping tickets with no worktree / `claimed_at: null`, or putting product tickets in **`smoke-local`** / **`qa-*`**.
3. Each ticket: `doing` → `testing` (AI) → **`local-ready`** via `worktree-finish`.
4. When **all** product tickets are **`local-ready`**: integrate → **`feature/{n}-{slug}`** + board card → prune tickets.
5. **One** human Local smoke on the feature (`smoke-local`) — `.agents/specs/human-smoke-instructions.md`.
6. Feature card: `qa-development` → `qa-stage` → `qa-uat` (env lines accumulate + resolve conflicts).
7. After UAT: tickets → **`done`**; then single vs batch land (above).
8. Delete ephemeral `feature/{n}-{slug}` only after Local + Production `main` have the landed unit — **then delete it in the same session** (worktree + local + origin; Local `git branch` = only `main`). Spec: `delete-ephemeral-feature-after-land.md`. Never delete `features/{development,stage,UAT}`.
9. On env QA failure: **env-qa-failure-recovery.md** — strip bad merge → fix `feature/{}` → human smoke-local again → **full** Dev→Stage→UAT. Batch `next-release` must only see the repaired tip.

## Forbidden for agents

| Action | Why |
|--------|-----|
| Human smoke per product ticket before integrate | Local smoke is **once**, on the integrated feature |
| Entering Dev/Stage/UAT before human approves Local **feature** smoke on `_epic` | Hard gate: `feature-local-smoke-gate.md` |
| Inventing `human-authorized` to leave `smoke-local` | Only after the human’s approve reply in-thread |
| Crediting a pre-integrate `ticket/…` export as feature Local smoke | Smoke must be on integrated `_epic` |
| Implementing product code on `_epic` / `feature/{}` before all tickets are `local-ready` + integrate | Skips ticket isolation; see `ticket-worktrees-required.md` |
| Moving product tickets into `smoke-local` or `qa-*` | Only the **`feature/{}` card** uses those columns |
| Forcing every feature through `next-release` when it is alone | Batch column is for **≥2** features; empty `9. NEXT-RELEASE` ⇒ single land |
| Inventing `release/{MM.DD}` for one feature without human ask | Dated release is the batch land unit only |
| Landing separate features onto Prod/`Local` `main` when a batch release was cut | Both mains get the **release** unit |
| Smoking / promoting `ticket/…` on Dev/Stage/UAT | Steady state smokes `feature/{n}-{slug}` only |
| Auto-cut `release/{MM.DD}` | Ask the human |
| Leaving a failed feature merge on `features/UAT` and still queuing `next-release` | Release would ship the broken tip |

`--force` past a human gate requires `--reason "human-authorized: …"` (harness `repuestos-pipeline`).

## Naming

| Ref | Role |
|-----|------|
| `ticket/{n}-{slug}/{ID}` | Local implementation; parks in **`local-ready`**; → **`done`** after feature UAT |
| `feature/{n}-{slug}` | Unified branch **and** board card; **only** human Local smoke + **`qa-*`**; alone may land → both `main`s |
| `features/development\|stage\|UAT` | Long-lived env lines (accumulate + conflict-resolve; never delete) |
| `next-release` (`9.`) | Board queue for **≥2** `feature/{}` only; count before every Prod path |
| `release/{MM.DD}` | Dated Production+Local land unit when batching (not for lone features) |

## Epic 0 exception (one-time)

Epic `0-promote-pipeline` **built** the pipeline the first time. That per-ticket / per-env path is **not** the ongoing product model. **Do not** treat new epics like epic 0.
