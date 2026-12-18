# Workflow Guidelines for repuestosRodieja

## Language rule (mandatory)

All files under `RepuestosRodieja_Deployment/.agents/` (this `AGENTS.md`, every skill, and any future specs/rules in this folder) **must be written in English only**. Do not add Spanish (or other languages) to this folder. Keep meaning identical when translating; do not change policy.

## Where agent docs live (skills / specs / rules)

| Location | Purpose | Goes through `feature/{}` → Dev/Stage/UAT → Production? |
|----------|---------|--------------------------------------------------------|
| `RepuestosRodieja_Deployment/.agents/` | Deployment pipeline skills/specs (`bootstrap`, `deploy`, `cut_next_release`, `single-vs-batch-production-land`, `production_db_export_gui`, `local_main_handoff`, …) | **No.** Version in the **deployment** repo only. Does not change app ports/DBs. No env re-smoke required for doc-only edits. |
| `1. Local/.../.agents`, `.cursor/rules`, `.linear` | Product board / Local agent rules | **Yes, if committed** on the Local feature. Promote into `features/{…}` when agents should see the same text in those worktrees. Still **no** app runtime change unless product code changed. |
| Product code (`0.database`, `1.backend`, `2.frontend`) | Runtime | **Yes.** Full promote + smoke as usual. |

**When to promote agent docs into env branches:** only if you want Dev/Stage/UAT checkouts to carry the updated Local rules/skills for agents working there. Pure `RepuestosRodieja_Deployment/.agents/` edits never require a `release/{MM.DD}` by themselves.

**Any coding agent (Cursor, Claude Code, Codex, Antigravity, …):** this folder is the portable pipeline playbook. Skills are Markdown under `.agents/skills/`; specs under `.agents/specs/`. Root `AGENTS.md` / `CLAUDE.md` are thin entry points into this file. Local `.cursor/rules` are Cursor conveniences — if they conflict, **prefer `.agents/`**. **Checklist discipline is enforced in Local `board.mjs` / harness** (not soft rules alone) so every tool that uses the board CLI fails the same way — `.agents/specs/product-ticket-checklist-gate.md` + `feature-card-env-checklist.md`.

## Architecture

Physically separate checkouts per environment under this deployment workspace:

| Folder | Branch / role | Notes |
|--------|----------------|-------|
| `1. Local/repuestosRodieja_Local` | Local repo: `main` + feature work (e.g. `feature/0.newharness`) | Board: `.linear` private.board. Only this folder is the Local checkout |
| `2. development/repuestosRodieja_development` | Production repo worktree: `features/development` (never parks on `main`) | Agent QA: `qa-development`. Branch leaves Production, not Local |
| `3. stage/repuestosRodieja_stage` | Production repo worktree: `features/stage` (never parks on `main`) | Agent QA: `qa-stage`. Branch leaves Production, not Local |
| `4. UAT/repuestosRodieja_UAT` | Production repo worktree: `features/UAT` (never parks on `main`) | Human smoke: `qa-uat` (one short instruction at a time). Local Docker smoke; not on EC2 |
| `5. Produccion/repuestosRodieja` | Production repo primary: `main` | Land only after UAT passes |

`2` / `3` / `4` are worktrees of `5. Produccion/repuestosRodieja` (repo `repuestosRodieja`). Feature work starts in `1. Local`, then is transferred into those production-based environment branches.

**Clone of `RepuestosRodieja_Deployment` only:** GitHub carries this factory plus **empty environment shells** (`.gitkeep` under `1.`–`5.`). Product trees are **not** in Deployment history — after clone, bootstrap clones `repuestosRodieja_Local` into `1. Local/`, `repuestosRodieja` into `5. Produccion/`, then adds Dev/Stage/UAT worktrees. Day-to-day each env keeps its own `.git`; Deployment’s `.git` is only the factory.

Promote order (steady state):

1. **Tickets (Local only):** `claim` → **`worktree-add`** → implement on **`ticket/{n}-{slug}/{ID}`** → `doing` → `testing` (AI) → **`local-ready`** via `worktree-finish`. **No human smoke per ticket.** Never put product tickets in `smoke-local` or `qa-*`. **Never** implement product code on `_epic` / `feature/{n}-{slug}` before integrate — `.agents/specs/ticket-worktrees-required.md`.
2. **When all tickets are `local-ready`:** `worktree-integrate` (prune every `ticket/…`) → git + board card **`feature/{n}-{slug}`** → **one human Local `smoke-local`** on that feature → then **`qa-development` → `qa-stage` → `qa-uat` (human)** on env lines that **accumulate** features. Feature-card checklist tracks those hops and **auto-syncs on `move`** — `.agents/specs/feature-card-env-checklist.md`.
3. After UAT: tickets → **`done`**. Then **mandatory ship-vs-batch gate** (`.agents/specs/single-vs-batch-production-land.md`): **count**, **ASK the human** (ship this `feature/{}` alone vs park in **`9. next-release`** for `release/{MM.DD}`), **wait**. Empty column `0` ≠ auto-ship. Do **not** push Prod `main` / EC2 until they answer.
   - Human **ship alone** → **`production`** as `feature/{}` with harness reason **`ship-alone`** (skip `next-release` + `release-uat`) → run `verify-prod-land-ready` + `verify-env-protected` → Prod `main` → EC2/Netlify → **Prod smoke** → **only then** Local `main`.
   - Human **hold / batch** → **`next-release`** with reason **`hold for next-release`** → cut `release/{MM.DD}` → board **`release-uat`** (guided human smoke on Local UAT) → verify scripts → Prod → **Prod smoke** → **only then** Local `main`. Specs: `release-uat-smoke.md`, `prod-land-board-gate.md`, `protected-env-config-check.md`, `release-notes-format.md`.
4. **Never** merge Local `main` before Production smoke OK — `.agents/specs/production-smoke-before-local-main.md`.
5. After Local `main` push + `land.json`: **delete ephemeral `feature/{n}-{slug}`** (worktree + local + origin) in the **same session**. **Done when** Local `git branch` shows **only** `* main` — `.agents/specs/delete-ephemeral-feature-after-land.md`.
6. **`completed`** → epic **`summarize`** (mark feature-card checklists so board shows **100%**, not ~92%).

**`smoke-local` is human and once per feature** (after integrate on `_epic`). **Hard stop:** no Dev / Stage / UAT until the human approves that smoke — `.agents/specs/feature-local-smoke-gate.md`. Do **not** invent `human-authorized` or credit pre-integrate ticket exports.  
Each confirmed smoke step is `board.mjs evidence` on the feature card so `/api/epic/{n}/summary` shows it — `.agents/specs/smoke-evidence-in-summary.md`. History alone does not count.  
**Environment QA** smokes the **unified** `feature/{n}-{slug}` only. Do **not** smoke `ticket/…` through Dev/Stage/UAT.  
If UAT (or Dev/Stage) fails: fix on Local **`feature/{n}-{slug}`**, not on `main` and not only on the env branch. When Local can show the same bug, remove that merge from the env lines, human smoke-local again, then **full** Dev → Stage → UAT (no skip). When the bug exists only because that env's schema or ports differ, put the repaired feature tip back on that env (protected files stay) and re-check there; later hops still run — `.agents/specs/env-qa-failure-recovery.md`. Do not carry a broken tip into `next-release` / Production.  
**Pre-land:** GUI-export a dated Production `.sql.gz` before land/EC2 restart when DDL (recommended always) — `.agents/specs/production-pre-land-db-backup.md`.  
After every successful Production land, refresh local Docker DBs from a Production dump.  
**Local↔Prod product parity:** same land unit on both mains **after Production smoke** — `.agents/specs/local-prod-product-parity.md` + `production-smoke-before-local-main.md`.  
**When `main` moves under open work:** merge into `feature/{}`. **Docs-only + no conflicts** with the feature’s work → **no** re-smoke. **Product** (or product-path conflicts) → re-smoke Local (+ UAT if past UAT). No loop — `.agents/specs/sync-main-into-open-work.md`.  
**`_linear/`** on disk is legacy cloud Linear (gitignored); safe to delete. Live board is **`.linear/`**.

**Epic 0 exception:** `0-promote-pipeline` built the pipeline the first time; orchestrator tickets walked each environment while creating it. That is not the ongoing model — see `.agents/specs/promote-unified-feature.md`.

First-time harness adaptation / first epic walk: **do not auto-promote**. Walk the board with the human step by step.

## Next release (batch — after human holds)

Board UI column **`9. NEXT-RELEASE`**: queue of **`feature/{n}-{slug}`** only (cross-epic on the private.board UI — see Local `board.global_columns`). **`0`** = empty — still **ask** ship-alone vs hold after every UAT.

1. After UAT OK + human **hold**: tickets → **`done`**; feature → **`next-release`**. Then **ASK** whether to **push handoff** (Deployment + Local board) so another clone can resume — skill **`next_release_push_handoff`** (`.agents/specs/next-release-sync-handoff.md`).
2. Ask the human to cut `release/{MM.DD}`; merge **every** waiting `feature/{}`; `RELEASE.NOTES`. Stale clones: skill **`next_release_pull_sync`**.
3. Sync tip to `features/UAT`; move cards → **`release-uat`**; **guided human smoke** (skill `release_uat_smoke`) **before** Production `main`.
4. Land **`release/{MM.DD}`** → Production `main` → Prod smoke → **only then** Local `main`. Docker refresh.
5. **`completed`** → **`summarize`** (complete feature-card checklists → board **100%**). Delete ephemeral `feature/*` after both mains have the release.

Skill: **`cut_next_release`**. Ship-alone only after human says so → **`deploy_environment_feature`**.

## Branch policy (environment vs ephemeral)

`ticket/…` (Local) → integrate **`feature/{n}-{slug}`** → merge into `features/development` → `features/stage` → `features/UAT` (accumulate + conflict-resolve) → (human UAT) → **either** `feature/{}` → Production `main` → Prod smoke → Local `main` **or** `next-release` → `release/{MM.DD}` → same order.  
**Delete ephemeral `feature/{n}-{slug}` only after Local `main` has the post–Prod-smoke merge — then delete it immediately** (worktree + branch + `origin`). Local `git branch` must show **only** `* main`. Spec: `delete-ephemeral-feature-after-land.md`. Do **not** delete the environment lines.

### Never delete (Production repo)

- `features/development`
- `features/stage`
- `features/UAT`

Hard rule for humans and agents: never `git branch -D`, never delete on GitHub UI, never `git push origin --delete` for these three.  
GitHub Free on a **private** repo cannot enforce rulesets/branch protection (`403` / “move to GitHub Team”). Prefer Pro/Team when available (ruleset: restrict deletions + block force-push on those three refs only).  
Fallback on Free: workflow `.github/workflows/restore-env-branches.yml` on Production `main` recreates those three branches from the pre-delete SHA if someone deletes them. Ephemeral `feature/*` branches are **not** restored.

### May delete (after land)

- Ticket / work branches such as `feature/*` (singular `feature/…`), once merged through the pipeline and Production smoke is OK.

## First clone / machine bootstrap (mandatory before feature work)

If the workspace was just cloned, Docker/board/DBs are unproven, or the user asks to start working on a fresh machine, follow skill **`bootstrap_local_environments`** first:

1. Ensure folder layout (`.gitignore`, `.agents`, `1. Local` … `5. Produccion`)
2. Free board ports `47481` / `47482`, start Local `.linear` UI, show `http://127.0.0.1:47482`
3. Verify Docker `SistemaPrincipal`
4. Guide the human to export Production data (agents have no EC2/RDS SSH)
5. Ensure `features/{development,stage,UAT}` worktrees under `2` / `3` / `4`
6. Load the dump into the four local Docker databases
7. Only then create board tickets and implement in Local worktrees

Human smoke / gates (`smoke-local`, `qa-uat`, Production EC2, DDL, GUI export): **exactly one human action per message**, **at most one short paragraph**, then one fenced target. Label with **“Open this URL:”** / **“Click:”** / **“Run this command:”**. **`Open this URL:` fence = bare URL only** (no `→ Base de datos → Exportar` in the same fence). For Production/EC2/DDL/`reset --hard`/restart: that paragraph must say **effect + risk** in plain language (what changes / what does not / downtime). Never stack pull+DDL+rebuild+smoke, never multi-step lists, never a bare URL without lead-in. Spec: `.agents/specs/human-smoke-instructions.md`.

## Critical configuration rules (environment-specific configs)

When merging features between environments, **NEVER** overwrite that environment's specific configuration.

1. **Local, Development, Stage, and UAT** (this machine, not AWS). Each has its own database, backend port, and Vite port. A production dump may be imported into each DB. Never point two of them at the same schema. Do not run UAT on the production EC2 (`t3.small` already hosts Contable + Repuestos APIs).

   | Environment | Docker DB | Backend | Vite (`vite.config.ts`) | Vite proxy → API |
   |-------------|-----------|---------|-------------------------|------------------|
   | Local | `repuestos_rodieja` | `8082` | `5173` | `127.0.0.1:8082` |
   | Development | `repuestos_rodieja_development` | `8087` | `5174` | `127.0.0.1:8087` |
   | Stage | `repuestos_rodieja_stage` | `8088` | `5175` | `127.0.0.1:8088` |
   | UAT | `repuestos_rodieja_uat` | `8089` | `5176` | `127.0.0.1:8089` |

   Board UI (Local `.linear`): **47481 / 47482** — never Contable’s **47381 / 47382**.

   Each env’s `CorsConfig.java` must allow that env’s Vite origin (`http://localhost:517x` / `http://127.0.0.1:517x`). Production keeps `https://repuestos.tuprimernegocio.org` (and may still list local Vite for builds — do not overwrite Prod JDBC with Docker).

   **Collision with Contable:** Contable uses backends `8080`/`8084`–`8086`, FE `3000`–`3003`, DBs `sistema_vehicular*`, board `47381`/`47382`. Repuestos must stay on the table above.

2. **Production configuration**:
   - Database: AWS RDS (`tu1negocio.cxikgks2ghni.us-east-2.rds.amazonaws.com`) / `repuestos_rodieja`
   - Public site: `https://repuestos.tuprimernegocio.org` · API: `https://api-repuestos.tuprimernegocio.org`
   - Backend port on EC2: `8082` (systemd unit `repuestos-rodieja.service`)
   - Do not create `repuestos_rodieja_uat` on RDS or a second Repuestos process on that EC2 for this pipeline.

**Protected files** (environment-sensitive; on conflict keep the destination environment version `HEAD`):

- `1.backend/repuestos/src/main/resources/application.properties`
- `1.backend/repuestos/src/main/java/com/t1negocio/repuestos/config/CorsConfig.java`
- `2.frontend/repuestos/vite.config.ts`

After every promote hop and **before** Production `main` land, run Local `.linear/scripts/verify-env-protected.mjs` (and `verify-prod-land-ready.mjs` before Prod land) — `.agents/specs/protected-env-config-check.md` + `prod-land-board-gate.md`.

## Database / schema changes (mandatory)

Agents **do not have access to EC2 or RDS**. Therefore they **cannot** apply DDL in production, verify live columns, or restart the service on the server. They may only merge Git carefully and **stop** when a human is required.

### Signals that a feature touches schema

Any of these paths in the feature diff:

- `0.database/canonical_sql/*.sql` (DDL / views / triggers / SPs)
- Large changes under generated jOOQ sources **because** the local schema changed
- Scripts under `0.database/scripts/` (`setup_db.py` / `drop_db.py` / `ensure_db.py` / `load_mocks.py`)

### Rules

1. **Merging SQL ≠ production DB updated.** Git updates files; RDS only changes if a human applies SQL or a controlled process on EC2.
2. If the feature includes DDL → **do not** `git push` to production `main` until the human confirms: RDS backup + SQL applied in prod + smoke.
3. Record the production `main` SHA **before** the merge (`git rev-parse main`) — that is the rollback point.
4. **Dumps / Docker refresh — Local ≠ Production**:
   - **Local / Dev / Stage / UAT:** MariaDB in Docker (`SistemaPrincipal` on `3306`). Schemas `repuestos_rodieja{,_development,_stage,_uat}`.
   - **Production:** RDS only. This product has **no Contable-style admin Exportar UI** — skill `production_db_export_gui` guides a dated dump the human already keeps (or a careful EC2 dump). Never import a dump into RDS from this factory.
   - Never load Contable (`sistema_vehicular*`) dumps into Repuestos schemas (or the reverse).
5. jOOQ / SQL in the merge must match the schema production **will have** after human DDL. If prod still lacks the column/view, the new jar can break screens even if the Git merge is clean.
6. After merging only Java/FE **without** DDL → proceed with the usual deploy skill (respecting protected files).

### Human checklist (EC2 / RDS) — the agent prints it, does not execute it

When there is DDL, the agent must show (not run) something equivalent to:

1. RDS backup / snapshot
2. Apply schema SQL in prod (numbered `canonical_sql` order or agreed migration)
3. Sync / rebuild / restart / verify — **exact commands** in `.agents/skills/deploy_environment_feature/SKILL.md` → “EC2 guide” (Corretto 21, `systemctl restart repuestos-rodieja.service`)
4. Smoke: login + critical screens (search, yard, admin)
5. Only then consider the deploy “complete”

Even without DDL, after landing `main` the agent still walks the human through that same EC2 guide (one pasteable command at a time). Post-land Docker refresh uses `production_db_export_gui` (dated dump → four local schemas).

## Additional critical rules

1. **Netlify ESLint build**: Netlify runs with `CI=true`, so warnings (e.g. unused imports `no-unused-vars`) are fatal and stop the build. ALWAYS remove unused variables/imports before shipping React code to Production.
2. **Sibling Contable factory**: do not share board ports, Docker schema names, or backend/Vite ports with `RodiejaContable_Deployment`.
3. **Board**: Observe promote progress on Local `.linear` (UI `http://127.0.0.1:47482`). Living summary covers Local through Production, not Local only. The board lives in **`repuestosRodieja_Local`**, not Contable Local.
