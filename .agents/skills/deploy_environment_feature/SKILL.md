---
name: deploy_environment_feature
description: >-
  Promotes a feature along Local → Development → Stage → UAT → Production while
  preserving each environment's configs (DB, API, Ports). Stops for human
  confirmation on DDL and for human smoke on UAT. If the machine was just
  cloned, use bootstrap_local_environments first.
---
# Deploy Feature along the Environment Pipeline

## Language

Content in this skill (and all of `RepuestosRodieja_Deployment/.agents/`) must remain **English only**. See `AGENTS.md` → Language rule.

## When

Use when the user asks to move work from one environment to the next (Local → Development → Stage → UAT → Production).  
**First-time harness adaptation:** do **not** auto-promote; walk the Local `.linear` board with the human step by step.

If the machine was just cloned or local DBs/board/Docker are not ready, run **`bootstrap_local_environments`** before any promote hop.

## Folders and branches

| Step | Folder | Branch / repo |
|------|--------|----------------|
| Local | `1. Local/repuestosRodieja_Local` | Local repo — feature work, then Local `main`. Only this is Local |
| Development | `2. development/repuestosRodieja_development` | Production repo worktree — `features/development` (not `main`) |
| Stage | `3. stage/repuestosRodieja_stage` | Production repo worktree — `features/stage` (not `main`) |
| UAT | `4. UAT/repuestosRodieja_UAT` | Production repo worktree — `features/UAT` (not `main`) |
| Production | `5. Produccion/repuestosRodieja` | Production repo primary — `main` only after UAT passes |

`2` / `3` / `4` leave Production (`repuestosRodieja`), not Local. **Promote the unified Local `feature/{n}-{slug}`** into those lines each hop (`features/development` → `features/stage` → `features/UAT`). Env lines accumulate features and resolve conflicts. **Production `main` / Local `main`** receive either that single feature or a batched `release/{MM.DD}` — see `.agents/specs/single-vs-batch-production-land.md`. Do **not** promote `ticket/…` through environments.

**Never delete** `features/development`, `features/stage`, or `features/UAT`. Delete ephemeral `feature/{n}-{slug}` only after the matching land is on Local + Production `main`.

## Board order (never skip)

**This skill starts only after Local feature smoke is human-approved.** Hard gate: `.agents/specs/feature-local-smoke-gate.md`. If the feature card is still in `smoke-local` / the human has not approved `_epic` Local smoke → **stop**; do not merge into Development/Stage/UAT.

Product implementation is **not** done on `_epic` during ticket work: `claim` → `worktree-add` → `ticket/{n}-{slug}/{ID}` only — `.agents/specs/ticket-worktrees-required.md`.

**Tickets:** `doing` (ticket worktree) → `testing` (AI) → **`local-ready`** (`worktree-finish`). **No human smoke per ticket.**

**When all tickets are `local-ready`:** `worktree-integrate` → git + board card **`feature/{n}-{slug}`**; **delete all `ticket/…`**. Only `_epic` / `feature/{n}-{slug}` remains.

**Then one human Local smoke** on the feature card (`smoke-local`, **`_epic`**, 8082/5173). **Wait for the human approve.** Each confirmed step is `board.mjs evidence` on that card so `/api/epic/{n}/summary` shows it — `.agents/specs/smoke-evidence-in-summary.md`. Only then `qa-development` and this skill’s env hops.

**Feature card after Local OK:** `qa-development` → `qa-stage` → **`qa-uat` (human)** → tickets **`done`**, then **mandatory ship-vs-batch gate** (every time — `.agents/specs/single-vs-batch-production-land.md`). After each env `move`, the feature-card **env checklist auto-syncs** to the destination column — `.agents/specs/feature-card-env-checklist.md`. Never leave a feature card on `qa-*` with ticket-style Implement/Verify items (repair via skill **`feature_card_env_checklist`**).

**Ship-vs-batch gate** (every time after UAT):

1. Count ready `feature/{n}-{slug}`: **this** card + board **`9. next-release`** + any other UAT-green `feature/{}` waiting. State `next-release=N; ready=M`.
2. **STOP and ASK the human** (one short question): ship **this feature alone** to Production, **or** park in **`next-release`** for a batch `release/{MM.DD}`? Same pacing as other human gates — `.agents/specs/human-smoke-instructions.md`.
3. **Wait** for the reply. **Do not** move to `production`, push Prod `main`, or start EC2 until they answer.
4. Then follow their choice:

| Human says | Feature card next | Land unit |
|------------|-------------------|-----------|
| Ship alone | → **`production`** with `--reason "human-authorized: ship-alone — …"` (skip `next-release` + **`release-uat`**) | Run `verify-prod-land-ready.mjs --mode ship-alone` + `verify-env-protected.mjs` → that **`feature/{}`** → Prod `main` → EC2/Netlify → **Prod smoke** → **then** Local `main` |
| Hold for batch | → **`next-release`** with `--reason "human-authorized: hold for next-release — …"` (stop) | Later **`release/{MM.DD}`** → **`release-uat`** smoke → Prod via **`cut_next_release`** / **`release_uat_smoke`**. After park: **ASK** push handoff — **`next_release_push_handoff`**. |
| Regret hold | Already in **`next-release`**; human says ship now → **`next-release` → `qa-uat`** (`regret hold — ship-alone now`) → then ship-alone row above | Same as ship alone; clarify other queued cards stay |

**Empty `9. NEXT-RELEASE` (`0`) does not authorize auto-ship.** Count is a recommendation only. Never invent `human-authorized` for this gate. Generic `human-authorized` without `ship-alone` / `hold for next-release` is rejected by the harness.

After **every** env promote hop: `node .linear/scripts/verify-env-protected.mjs --env <dest>`. Before Prod `main`: `prod-land-board-gate.md` + `protected-env-config-check.md`. Update `RELEASE.NOTES` per `release-notes-format.md`.

- Never move product tickets through `smoke-local` or `qa-*`.
- Never promote while `ticket/…` branches or worktrees still exist.
- **Never** start Dev / Stage / UAT without a **human-approved** Local feature smoke on `_epic` (`feature-local-smoke-gate.md`). Never invent `human-authorized` for that gate. Never treat a pre-integrate ticket export as approval.
- Park tickets in **`done` only after feature `qa-uat`**. Never `--force` tickets into `done` early.
- Human gates (feature `smoke-local`, `qa-uat`, **`release-uat`** batch, Production EC2/DDL): **exactly one action + one short paragraph per message** — see `.agents/specs/human-smoke-instructions.md`. Ship-alone never enters `release-uat`.
- Epic 0 was the **only** human waiver of Local smoke. New epics do **not** get that waiver.
- After Production: single-feature land here; batch land via **`cut_next_release`**.
- **Never** merge Local `main` before human Production smoke OK — `.agents/specs/production-smoke-before-local-main.md`.
- After Prod smoke + Local `main` merge + push: write `summaries/land.json` (`epic_land_badges`), **then immediately** delete ephemeral `feature/*` (worktree + local + origin). **Verify** Local `git branch` is **only** `* main` — `.agents/specs/delete-ephemeral-feature-after-land.md`.

## 0a. Pre-land Production DB backup

Before Production `main` land or EC2 restart with a new JAR: guide a GUI **Exportar** and keep the dated `.sql.gz` (`production_db_export_gui` + `.agents/specs/production-pre-land-db-backup.md`). **Required** if the release includes DDL; **recommended** for every release. Code rollback = prior `main` SHA; dump = data cushion only — never casually re-import into RDS.

## 0. Pre-check: database / schema change?

Before promoting toward production, inspect the feature diff:

| If the feature includes… | Agent action |
|--------------------------|--------------|
| Only Java/FE/docs without DDL | Continue normal flow |
| `0.database/DB/01`–`04` SQL (schema), triggers, views, SPs | **STOP-THE-LINE**: human checklist; **do not** push prod `main` until DDL on RDS is confirmed |
| Only DB scripts under `0.database/` | Allowed **if** Production `application.properties` still points at RDS (never Docker localhost) |
| jOOQ regenerated due to new schema | Same stop if prod lacks that schema |

**Always** before touching prod `main`: `git rev-parse main` and report that SHA as the rollback point.

## Sync `main` into open work (before hops / land)

If Local or Production `main` advanced while this `feature/{}` is still open:

1. On Local: `git merge --no-ff origin/main` into `feature/{n}-{slug}` (protected Local props stay Local).
2. **Human Local smoke** on `_epic` again; stop if red.
3. Re-merge / confirm tip on every env line the card has **already** reached (`development` / `stage` / `UAT`), destination protected files win; `verify-env-protected.mjs` per env; agent-smoke Dev/Stage.
4. If the card is already in **`qa-uat` / `next-release` / `release-uat`:** **mandatory human UAT smoke** (5176/8089) after Local OK — do **not** skip because “no product diff.” Card stays parked (e.g. `next-release`) unless smoke fails.
5. Cards in **`next-release`**: same sync + env refresh + UAT smoke; stay parked until cut.

Full rules: `.agents/specs/sync-main-into-open-work.md`. **Product** main sync → Local (+ UAT if past UAT). **Docs-only** merge with **no conflicts** vs the feature’s work → merge OK, **no** re-smoke. Conflicts on product paths → smoke after resolve.

## Execution flow (each hop)

1. **Identify source and destination** checkouts and branches. If `main` moved since this tip was built, run **Sync `main` into open work** first.
2. **Transfer / merge** the feature into the destination branch (`features/development`, `features/stage`, `features/UAT`, or prod `main`). After the feature-card `move`, the env checklist must show that column’s boxes. If they stay open, `node scripts/board.mjs checklist-sync <FEATURE-ID>` from Local `.linear` before the next hop.
3. **Protected files** on conflict: keep destination `HEAD` for files listed in `AGENTS.md`. Keep feature versions for functional / new development files (including generated jOOQ).
4. **QA**
   - Development / Stage: agent smoke on that branch; on failure → **env-qa-failure-recovery** (remove bad merge from the env line, fix on `feature/{n}-{slug}`, re-merge, re-test). Move the board card only when green.
   - UAT: **human** smoke — **one action / one paragraph per message** (`.agents/specs/human-smoke-instructions.md`) — against `4. UAT/repuestosRodieja_UAT` and DB `repuestos_rodieja_uat`. Do not deploy UAT onto the production EC2. Move the card to `qa-uat` only when OK.
5. **UAT / env failure:** follow `.agents/specs/env-qa-failure-recovery.md`. Repair on Local **`feature/{n}-{slug}`**, never only on the env branch and never on Local `main`. If Local can show the same bug: **sacar** the broken tip → human **`smoke-local`** → **full** `qa-development` → `qa-stage` → `qa-uat` again (**no skipping hops**). If the bug exists only because that env's schema or ports differ from Local: keep the card on the env that failed, copy the repaired feature tip there (protected files stay), and re-check that step; later hops still run. Do **not** leave a fix only on UAT or jump straight to `next-release`. Single feature: re-land `feature/{}` only after the remaining path is green. Batch: only the **repaired** tip enters `next-release`.
6. **Production:** only after UAT passes. Move ticket to `production`, then `done`. Preserve prod credentials. Push only with explicit OK when DDL was involved.
7. **Cleanup (hard):** after Local push + `land.json`, delete ephemeral `feature/{n}-{slug}` (worktree + local + origin) **same session**; verify Local `git branch` is only `* main` (`delete-ephemeral-feature-after-land.md`).
8. **EC2 guide (text only; no SSH):** after prod `main` push, give the human **exactly one** copy-paste command per message. Each message: plain-language **Qué hace / Qué no hace / Riesgo** (non-expert), note they may **ask before running**, then `Run this command:` + one fence. Canonical explanations for sync / grep / mvn / **restart+curl** (and `local:000` vs `active`): `.agents/specs/ec2-production-commands.md`.  
   Remind: **git sync = whole repo on disk**; **mvn = JAR only**; **public FE = Netlify** from the same `main`.  
   Sequence (pace one-by-one; do not paste the block below to the human all at once — it is the agent checklist):

```bash
# 1) Sync whole tree
cd ~/repuestos-rodieja && git fetch origin && git checkout main && git reset --hard origin/main && git log -1 --oneline

# 2) Confirm protected Production config (expect 8082 + RDS host + repuestos_rodieja)
grep -E 'server.port|jdbc:mariadb|app.public.api-base' ~/repuestos-rodieja/1.backend/repuestos/src/main/resources/application.properties

# 3) Rebuild JAR only (JDK 21)
cd ~/repuestos-rodieja/1.backend/repuestos && JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto.x86_64 mvn -DskipTests package

# 4) Restart API + local HTTP check (downtime seconds; local:000 → wait+re-curl, see ec2-production-commands.md)
sudo systemctl restart repuestos-rodieja.service; sleep 8; systemctl is-active repuestos-rodieja.service; curl -s -o /dev/null -w 'local:%{http_code}\n' --max-time 10 http://127.0.0.1:8082/health

# 5) Human Prod smoke (browser → https://repuestos.tuprimernegocio.org)
# 6) Post-land DB refresh — dated dump → four Docker DBs (production_db_export_gui); avoid heavy dumps on t3.small
```

Jar path: `/home/ec2-user/repuestos-rodieja/1.backend/repuestos/target/repuestos-0.0.1-SNAPSHOT.jar`. Never build a second UAT backend on this EC2.

## End state

App code matches on Local `main`, `features/development`, `features/stage`, `features/UAT`, and production `main`. Each environment keeps its own DB/API/CORS settings. Living summary covers through Production.

## Troubleshooting

1. **Netlify ESLint (`CI=true`)** — remove unused imports/vars before shipping FE to Production.
2. **Dirty Audatex HTML on EC2** — use the sync command in step 8 (do not stash runtime HTML into git).
3. **Broken screens after schema deploy** — jar expects columns RDS does not have yet; apply DDL or roll back to the recorded `main` SHA.
4. **Never import dumps into RDS** from this factory — local Docker only.
5. **Maven wrong Java** — always set `JAVA_HOME` to Amazon Corretto 21 on EC2 as in step 8.
