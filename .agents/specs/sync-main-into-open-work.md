# Sync `main` into open feature / env work

## Intent

When **either** Local `main` or Production `main` advances (another land), open work must absorb that tip **before** continuing promote or Production land. Otherwise Dev/Stage/UAT/`next-release` carry a stale base and Production conflicts explode late.

This is **not** a substitute for the normal promote order. It is a **re-base of product tip** onto the current mains, with protected configs preserved.

## Which `main`?

| Repo / branch being updated | Merge **from** | Checkout |
|-----------------------------|----------------|----------|
| Local `feature/{n}-{slug}` (and `_epic`) | Local **`main`** (`repuestosRodieja_Local`) | `1. Local/…` |
| Prod lines `features/development\|stage\|UAT` | Production **`main`** (`repuestosRodieja`) | `2.` / `3.` / `4.` worktrees |
| `release/{MM.DD}` (batch cut) | Prefer cut **from** current Production `main`, then merge waiting `feature/{}` tips | `5. Produccion` |
| Local `main` | **Never** absorb Prod here until **Prod smoke OK** | `production-smoke-before-local-main.md` |

Do **not** merge Production `main` into Local `feature/{}` (different remotes). After Prod smoke, Local `main` gets the **same product tip** (parity), then open Local features merge **Local** `main`.

## When to sync

Trigger **before the next forward hop or Production land** if the relevant `main` moved since this feature’s tip was last synced — **but classify the delta** (see **No loop** below):

1. After another **product** feature/release landed and Local `main` (or Prod `main`) advanced.
2. Before promoting a long-lived `feature/{}` that sat in `next-release` while others shipped **product**.
3. Before cutting `release/{MM.DD}` (release branch must start from current Prod `main`).
4. Before ship-alone Prod land if Prod `main` moved under you (rare; still sync Local feature ← Local `main` after parity, and confirm Prod tip).

## No loop (board/docs vs product)

Syncing `feature/{}` ← `main` **must not** itself push Local/Prod `main`. The merge commit lives on **`feature/{n}-{slug}`** (and env lines), not on `main`.

| What landed on `main` since last sync | Merge into open `feature/{}`? | Re-smoke Local (+ UAT if already past UAT)? |
|--------------------------------------|-------------------------------|-----------------------------------------------|
| **Product** paths (`0.database/**`, `1.backend/**`, `2.frontend/**` — excl. jOOQ-only noise unless schema intent changed) | Yes (`git merge --no-ff`) | **Yes** — full path |
| **Docs-only** (`.linear/**`, `.cursor/**`, `.agents/**`, `AGENTS.md`, `CLAUDE.md`, board HTML summaries, `RELEASE.NOTES` with no product files) **and merge has no conflicts** with work already on the feature branch | Yes (hygiene / before cut) | **No** — docs-only + clean merge never needs re-smoke |
| **Docs-only** but merge **conflicts** with the feature’s worked paths | Yes — resolve; if conflict touched **product** files the feature owns, treat as product; if only docs/board files conflicted, finish merge and **still no** product re-smoke | Only if product paths were in conflict / changed |
| Mixed (product + docs) | Yes | Treat as **product** (full smokes) |

**Hard rule (human):** docs-only on `main`, and `git merge --no-ff origin/main` into `feature/{}` completes **without conflicts** against that branch’s work → **no** Local/UAT re-smoke. Conflicts against feature product work → smoke after resolve.

**Forbidden loop:** push board rules to Local `main` → sync feature → smoke UAT → push more board notes → …  
**Break it:** docs-only clean merges skip smoke; only **product** (or conflicted product) restarts the smoke cycle.

Recording evidence after a product sync does **not** require committing to `main`. Board History / evidence on the feature card is enough.

## Local procedure (`feature/{n}-{slug}`)

On Local, from the feature worktree / `_epic` (or the feature branch checkout):

```bash
git fetch origin
git checkout feature/{n}-{slug}
git merge --no-ff origin/main
# resolve conflicts → see below
git push origin feature/{n}-{slug}
```

`--no-ff` keeps an explicit merge commit (easier audit). Rebase is **not** the default here (shared feature branches / `_epic`).

### Conflict policy

| Path class | Keep |
|------------|------|
| Protected Local files (`application.properties`, `CorsConfig.java`, `vite.config.ts`) | **Local / feature branch** values (ports 8082, Docker DB, `(Repuestos: Local Docker DB repuestos_rodieja)`, localhost CORS) |
| Product code / DDL / FE feature files | Prefer **combine** both tips; do not drop earlier landed methods/fields (e.g. `exportPrefix`) |
| Generated jOOQ | Match the schema this branch intends; regenerate if needed |

Then run `verify-env-protected.mjs --env local`.

### Hard gate — when re-smoke is required

After `git merge --no-ff origin/main` into `feature/{}`:

1. Classify the merge (**No loop** table). **Docs-only + no conflicts** → push feature tip; **skip** Local/UAT re-smoke; do not refresh env product tips unless product files changed.
2. **Product** (or docs merge that conflicted on product paths) → **Human Local smoke** on `_epic` (8082/5173).
3. Only if that smoke OK → env cascade below. If the card is already in **`qa-uat` / `next-release` / `release-uat`:** **mandatory human UAT** (5176/8089). Do **not** invent `human-authorized`.
4. “No product diff” after a **product** land is **not** a skip (JAR/FE/process drift). Docs-only clean merge **is** a skip.

If the card was already past `smoke-local`, keep the board column; re-smoke is safety after **product** sync, not a rewind unless smoke **fails** (`env-qa-failure-recovery.md`).

## Env cascade (only as far as the card has already gone)

Goal: every immortal line that **already contains** this feature tip also contains the new `main` product base.

| Feature card column | Sync Local feature ← Local `main` + Local smoke | Then merge updated tip into… | Agent/human smoke |
|---------------------|--------------------------------------------------|------------------------------|-------------------|
| `smoke-local` / `local-ready` (not yet Dev) | Yes | *(stop — no env yet)* | Local only |
| `qa-development` | Yes | `features/development` | Agent Dev smoke |
| `qa-stage` | Yes | `features/development` **and** `features/stage` | Agent Dev + Stage |
| `qa-uat` / after UAT / `next-release` / `release-uat` | Yes (product sync) | `development` + `stage` + `features/UAT` | Agent Dev/Stage + **mandatory human UAT** (after product sync only) |
| About to land Prod | Yes + verifies | Env lines current; land unit includes synced tip | Prod land gates unchanged |

**Do not** invent hops the card has never taken. **Do** refresh every env that already has the feature after a **product** sync.

**UAT after sync:** mandatory when the sync was **product** (or product-path conflicts) and the card is already past UAT. **Not** after docs-only clean merges. Card stays in its column unless smoke fails.

On each env merge:

1. Merge updated `feature/{n}-{slug}` (or product tip) into that env branch **or** merge Production `main` into the env line first, then re-merge the feature — whichever yields a cleaner tip; **protected files = destination env wins**.
2. `verify-env-protected.mjs --env <dest>`.
3. Smoke that env before moving on.

## `next-release` queue

Each parked `feature/{}` is independent while waiting:

1. Sync that Local `feature/{}` ← Local `main` (`git merge --no-ff`) + Local smoke when **product** `main` moved (or at cut — see below).
2. Refresh env lines that already carry it (usually through UAT) as in the table — **yes**, updating `feature/{}` implies updating `features/development|stage|UAT` so those immortal lines carry the same product tip (destination protected files win).
3. Card stays in **`next-release`** until the human cuts `release/{MM.DD}`.

### Before cutting `release/{MM.DD}` (mandatory)

For **every** queued `feature/{n}-{slug}`:

1. On Local: `git merge --no-ff origin/main` into that `feature/{}` (all of them, not only the newest).
2. Per feature, classify (**No loop**): **docs-only + no conflicts** → no Local/UAT re-smoke for that merge. **Product** or **conflicts on product paths** → Local smoke (+ UAT if already past UAT).
3. If product tip changed: promote/confirm into `features/development` → `stage` → `UAT`. Docs-only clean merge does not require env product re-promote. Never merge Local `main` into the Production repo.
4. Optionally: on Prod repo, `git merge --no-ff origin/main` into `features/{development,stage,UAT}` first (hygiene); protected env files stay env.
5. Create `release/{MM.DD}` **from current Production `main`**, merge each synced feature’s product tip **serially**, `RELEASE.NOTES`, push release, put tip on `features/UAT`, board **`release-uat`** smoke (combined release — always, this is not the per-feature sync re-smoke) — `cut_next_release`.

Empty queue / other epics’ cards: sync only features in the cut list; do not silently rewrite unrelated tips.

## Production `main` → env lines (optional hygiene)

Env lines are **not** required to equal `main` history day-to-day, but after a Prod land it is healthy to:

```bash
# in each of 2/3/4 worktrees, on features/{development,stage,UAT}
git fetch origin
git merge --no-ff origin/main
# keep env protected files
```

…then re-merge any still-open feature tips. Prefer doing this when starting the next promote hop or when cutting a release.

## Forbidden

- Merging Local `main` **before** Prod smoke for the land that is about to update Local (`production-smoke-before-local-main.md`).
- Syncing only git and skipping Local (or UAT) smoke when the tip that humans hit changed.
- Overwriting env/Prod protected configs with Local tip.
- Dropping shared-file fields while resolving conflicts (`protected-env-config-check.md`).
- Assuming `next-release` cards are current without an explicit sync after another land.

## Related

- Skills: `deploy_environment_feature`, `cut_next_release`
- Specs: `promote-unified-feature.md`, `env-qa-failure-recovery.md`, `local-prod-product-parity.md`, `protected-env-config-check.md`
