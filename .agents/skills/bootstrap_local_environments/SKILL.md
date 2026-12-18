---
name: bootstrap_local_environments
description: >-
  First-time setup after cloning RepuestosRodieja_Deployment: free board ports,
  start private.board, verify Docker, import a Production dump into Local /
  Development / Stage / UAT databases, then begin feature work on .linear.
  Use when the user clones the deployment workspace, asks to start working,
  or something fails during local environment bootstrap.
---

# Bootstrap local environments (after clone)

## Language

Content in this skill (and all of `RepuestosRodieja_Deployment/.agents/`) must remain **English only**. See `AGENTS.md` → Language rule.

## When

Use this skill **before** normal feature work if any of these are true:

- The user just cloned `RepuestosRodieja_Deployment` (or the nested checkouts are missing / empty)
- The user asks to start working and Docker / board / DBs are not proven healthy
- Board UI, Docker MariaDB, or environment DBs fail during setup

Do **not** skip ahead to promote / Production deploy until this bootstrap is done once on the machine.

Related skills after bootstrap:

- Feature work + board: Local `.linear` + `promote-pipeline`
- Promote hops: `deploy_environment_feature`
- If origin already has cards in **next-release**: run **`next_release_pull_sync`** so board + `features/*` match the team queue (`.agents/specs/next-release-sync-handoff.md`)

## Non-negotiables

1. One composition of folders must work together: `.gitignore`, `.agents`, `1. Local`, `2. development`, `3. stage`, `4. UAT`, `5. Produccion`.
2. Feature implementation happens in **Local** (ticket worktrees). `2` / `3` / `4` are Production-repo worktrees with local Docker DBs and ports.
3. **Human smoke** (`smoke-local`, `qa-uat`, Production): **exactly one action + one short paragraph per message**; one fenced URL/command — see `.agents/specs/human-smoke-instructions.md`.
4. Agents do **not** SSH to EC2/RDS. Production export is a **human** step the agent guides.
5. Do not run a second Rodieja backend on the production EC2 for UAT.
6. Never delete `features/development`, `features/stage`, or `features/UAT`. Ephemeral `feature/…` ticket branches may be deleted only after Production land + smoke.

## Target layout after bootstrap

| Folder | Repo | Branch | Docker DB | Backend | Frontend |
|--------|------|--------|-----------|---------|----------|
| `1. Local/repuestosRodieja_Local` | `repuestosRodieja_Local` | feature work / `main` | `repuestos_rodieja` | `8082` | `5173` |
| `2. development/repuestosRodieja_development` | `repuestosRodieja` worktree | `features/development` | `repuestos_rodieja_development` | `8087` | `5174` |
| `3. stage/repuestosRodieja_stage` | `repuestosRodieja` worktree | `features/stage` | `repuestos_rodieja_stage` | `8088` | `5175` |
| `4. UAT/repuestosRodieja_UAT` | `repuestosRodieja` worktree | `features/UAT` | `repuestos_rodieja_uat` | `8089` | `5176` |
| `5. Produccion/repuestosRodieja` | `repuestosRodieja` primary | `main` | RDS `repuestos_rodieja` (not Docker) | `8082` (server) | Netlify |

Board UI (default): API `127.0.0.1:47481`, UI `http://127.0.0.1:47482`.

## Execution order (do not reorder)

### 1) Verify the workspace folders

Confirm these exist under the deployment root:

- `.gitignore` (nested checkouts ignored)
- `.agents/` (English)
- `1. Local/repuestosRodieja_Local` (git)
- `5. Produccion/repuestosRodieja` (git)
- Prefer `2` / `3` / `4` already present as worktrees of Production; if missing, create them in step 5 after Production clone is healthy

If nested repos are missing: guide clone of Local + Production remotes into those paths (human must supply remotes they use). Do not invent credentials.

### 2) Free board ports, then start private.board

Before starting work, check that board ports are free:

```powershell
Get-NetTCPConnection -LocalPort 47481,47482 -State Listen -ErrorAction SilentlyContinue
```

If occupied: identify the process, tell the human, and only free the port if it is a stale board from this project (do not kill unrelated tools without asking).

Start the board from Local:

```powershell
cd "1. Local\repuestosRodieja_Local\.linear"
npm run ui:install
npm run ui
```

Then open the UI for the human:

- Prefer the IDE browser / Simple Browser at `http://127.0.0.1:47482`
- Or tell them to open that URL in their browser

One paragraph to the human: board is up; they should see the epic list / columns. Do not start coding until they confirm they can see the UI (or until you verified the snapshot yourself).

### 3) Docker MariaDB (`SistemaPrincipal`)

Check Docker:

```powershell
docker version
docker ps -a --filter "name=SistemaPrincipal"
```

If Docker Desktop is down: one paragraph — start Docker Desktop, wait until `docker ps` works, paste output.

If container exists but stopped: `docker start SistemaPrincipal`, then wait until:

```powershell
docker exec SistemaPrincipal mariadb -uroot -p123456 -e "SELECT 1"
```

If the container does not exist: stop and ask the human how they normally create `SistemaPrincipal` on this machine (image/name/port `3306`). Do not invent a destructive `docker run` that conflicts with an existing MariaDB on `3306` without confirmation.

Default local DB credentials used by scripts/properties: user `root`, password `123456`, host `localhost`, port `3306`.

### 4) Human exports Production data

Agents cannot reach RDS. Follow `production_db_export_gui` / `.agents/specs/production-db-export-gui.md` (**no Contable-style admin Exportar UI** on this product):

1. Ask for an existing dated Production dump of `repuestos_rodieja`, or guide the dump process the human already uses (one step per message).
2. Expect `repuestos_rodieja_yyyyMMdd_HHmmss.sql.gz` on this PC (typical Downloads).
3. Confirm file size > 0 and that the filename contains a timestamp before importing.

Avoid heavy live dumps on the shared `t3.small` when a recent dump already exists.

Never import that dump into RDS. Never run Local `setup_db.py` / `drop_db.py` against Production. Never load Contable (`sistema_vehicular*`) dumps here.

### 5) Ensure environment checkouts (Production worktrees)

From `5. Produccion/repuestosRodieja` (must be on `main`, clean enough for worktrees):

```powershell
git fetch origin
git worktree list
```

If missing, add (names must match the deployment folders):

```powershell
git worktree add -b features/development "..\..\2. development\repuestosRodieja_development" origin/features/development
git worktree add -b features/stage "..\..\3. stage\repuestosRodieja_stage" origin/features/stage
git worktree add -b features/UAT "..\..\4. UAT\repuestosRodieja_UAT" origin/features/UAT
```

If remote branches do not exist yet: create them from `origin/main`, apply protected Docker DB/port/`CorsConfig`/`vite.config.ts` as in `AGENTS.md`, keep branches **local-only** until the human asks to push `features/{development,stage,UAT}`. Prefer matching an already-bootstrapped machine.

Verify each env with:

```powershell
node "1. Local\repuestosRodieja_Local\.linear\scripts\verify-env-protected.mjs"
```

### 6) Load the dump into the four local databases

Rewrite schema name on import. Never leave unqualified `USE repuestos_rodieja` pointed at the wrong target.

Targets:

1. `repuestos_rodieja` (Local)
2. `repuestos_rodieja_development`
3. `repuestos_rodieja_stage`
4. `repuestos_rodieja_uat`

Use Local `0.database/scripts/` (`ensure_db.py` / `setup_db.py` / team dump-import helpers). Prefer a real CPython 3.10 path — not MySQL Shell’s `python.exe`.

If a Contable-style `import_envs_from_dump.py` is missing here, import one schema at a time with the scripts this product already ships, rewriting the schema name per target. Do not invent Contable-only provenance tables.

One human confirmation after: each schema exists and env tips still pass `verify-env-protected.mjs`.

### 7) Only then start feature work on `.linear`

When board UI is up and the four DBs are loaded:

1. Create / claim the epic and tickets on the board
2. `claim` → `worktree-add` → implement **only** inside `.worktrees/{n}-{slug}/{ISSUE_ID}` on `ticket/{n}-{slug}/{ISSUE_ID}` — **not** `_epic` until integrate (`.agents/specs/ticket-worktrees-required.md`)
3. AI `testing` → `worktree-finish` → **`local-ready`** (**per ticket**, no human smoke)
4. When all tickets are `local-ready`: `worktree-integrate` → feature card → **one** human Local `smoke-local` → promote with `deploy_environment_feature` (Dev → Stage → UAT → Production)

Living summary covers the whole path through Production, not Local only.

## Human smoke rules (copy-paste required)

Canonical: `.agents/specs/human-smoke-instructions.md`.

For `smoke-local`, `qa-uat`, Production EC2/DDL, and GUI export gates:

- Exactly **one** human action per message
- At most **one short paragraph** of prose (no “then do X, then Y” lists)
- Lead with **“Open this URL:”** / **“Click:”** / **“Run this command:”**
- If Production/EC2/DDL/`reset --hard`/restart: same paragraph must state **effect + risk** (what changes / what does not / downtime)
- Then **one** fenced copy-paste block, for example:

Open this URL:

```text
http://localhost:5176/inventario
```

Run this command:

```powershell
docker exec SistemaPrincipal mariadb -uroot -p123456 -e "SHOW DATABASES LIKE 'repuestos_rodieja%';"
```

- Approving one **feature** Local smoke does not approve another feature
- UAT smoke uses `http://localhost:5176` + backend `8089` + DB `repuestos_rodieja_uat` (not the public production URL, unless the human explicitly chooses a future separate UAT URL)

## Failure cheatsheet

| Symptom | Likely cause | What to do |
|---------|--------------|------------|
| Board UI blank / connection refused | Ports `47481`/`47482` busy or `npm run ui` not started | Free ports; restart from `.linear` |
| `mvn: command not found` / old Java | Wrong `JAVA_HOME` | Use JDK 21; set `JAVA_HOME` for the shell |
| jOOQ codegen wants `localhost:3306` | Codegen profile | Build with `-Djooq.codegen.skip=true` when generated sources already exist |
| Login works in curl but browser fails | CORS | Dev/Stage/UAT `CorsConfig` must allow that env’s Vite origin (`5174`–`5176`) |
| App writes into Local DB while “on UAT” | Wrong JDBC URL / shared schema | Fix `application.properties`; re-run `verify-env-protected.mjs` |
| Docker `SELECT 1` fails | Daemon / container down | Start Docker Desktop + `docker start SistemaPrincipal` |
| Import touches wrong schema | Dump still has `` `repuestos_rodieja` `` | Abort; rewrite name before piping to MariaDB |
| EC2 / production outage during local Maven | Do not build heavy jars on the small prod EC2 | Build only on this machine for Dev/Stage/UAT |

## Done criteria for bootstrap

- Human can open `http://127.0.0.1:47482`
- `SistemaPrincipal` answers `SELECT 1`
- Four Docker databases exist with matching table counts from the Production dump
- `2` / `3` / `4` are Production worktrees on `features/{development,stage,UAT}` with local ports/DBs
- Agent may create the feature epic/tickets and start Local worktrees
