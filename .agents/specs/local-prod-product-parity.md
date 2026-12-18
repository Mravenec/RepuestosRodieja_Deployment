# Local `main` ↔ Production product parity

## Intent

Whatever unit lands on **Production `main`** must land on **Local `main`** as the **same unit** so product files match — **but only after Production smoke is OK**. Env lines (`features/*`) may differ. Protected configs stay per environment.

## Gate before Local `main`

**Hard stop:** do **not** merge into Local `main` until Production smoke is human-approved.  
Canonical: `.agents/specs/production-smoke-before-local-main.md`.

Repair / strip / `next-release` rework happens on **`feature/{}`** (or the release branch) while Local `main` still lacks the unit.

## Land unit

| Production `main` received | Local `main` receives **after Prod smoke OK** |
|----------------------------|-----------------------------------------------|
| Single **`feature/{n}-{slug}`** | Same **`feature/{n}-{slug}`** |
| Batched **`release/{MM.DD}`** | Same release contents / same feature set |

See `.agents/specs/single-vs-batch-production-land.md`.

## Two GitHub remotes (hard)

| Checkout | Remote repo | Has `release/{MM.DD}`? |
|----------|-------------|------------------------|
| `5. Produccion/repuestosRodieja` | `repuestosRodieja` | **Yes** — cut/land here |
| `1. Local/repuestosRodieja_Local` | `repuestosRodieja_Local` | **No** by default |

Agents **cannot** `git merge release/12.11` on Local — that ref lives on the Production remote. After Prod smoke OK, bring **the same product file tip** onto Local `main` (copy/cherry from Local `feature/{}` tips or from Prod `main` product paths), keep Local protected props (`8082`, Docker DB, `(Repuestos: Local Docker DB repuestos_rodieja)`), then commit + push Local `main`. Optional future: also push `release/{MM.DD}` to the Local remote if the human wants a true merge there.

## Required before “done / aligned”

1. Production `main` has the land unit (record SHA + rollback SHA).
2. EC2 deploy steps done; **human Production smoke approved**.
3. Merge that unit into Local **`main`** (board conflicts: keep Local summarize/100% board).
4. Spot-check feature paths on Local `main`; optionally SHA-compare non-protected product files to Production.
5. Push Local `main`.
6. Write `.linear/epics/{n}-{slug}/summaries/land.json` (**Landed Local** / **Landed Prod**) — see `epic-land-badges.md`.
7. Delete ephemeral Local `feature/*` for landed features **immediately after** the Local merge + push + `land.json` (same session). **Verify** `git branch` → only `* main`. Spec: `delete-ephemeral-feature-after-land.md`.
8. Only then print `local_main_handoff` (or state parity OK).

## Do not

- Merge Local `main` right after Production `git push` (before Prod smoke).
- Claim alignment while the unit exists only on a worktree / env branch / Production without smoke.
- Overwrite Production protected files with Local CORS/ports.
- Expect Dev/Stage/UAT to share `main` history.
- Stage `_linear/` or `.worktrees/` (`_linear/` is legacy cloud Linear — **safe to delete from disk**; board is `.linear/`).

## Incomplete file copy (hard lesson)

When promoting by **copying** a shared product file into `features/*` or Prod `main`, never overwrite with a tip that **drops** fields/methods from earlier features. Epic 4 copied `DatabaseImportExportService.java` for UTC provenance and removed `out.put("exportPrefix", …)` (and later the interface method was also gone on Local) → Production FE fell back to `LOCAL_` download names.

**Mandatory:** after each promote hop run `node .linear/scripts/verify-env-protected.mjs --env <dest>` (from Local). Before Prod `main` land also run `verify-prod-land-ready.mjs`. Specs: `protected-env-config-check.md`, `prod-land-board-gate.md`.

Before copy/commit: diff against destination `HEAD` and **re-apply** any status keys / interface methods / CORS exposes the destination still needs. Prefer merge over blind overwrite.

**Also (release/12.11):** copying `DatabaseImportExportRepository.java` from `features/UAT` onto Prod `release/{}` **reverted** a Production-only mtime/`PREFIX_` dump picker. Always `git diff` the staged file against destination `HEAD` and drop unrelated env-line regressions before commit.

## Related

- `production-smoke-before-local-main.md`, `local_main_handoff`, `cut_next_release`, `deploy_environment_feature`
- Local rule: `.cursor/rules/local-main-handoff.mdc`, `.cursor/rules/production-smoke-before-local-main.mdc`
