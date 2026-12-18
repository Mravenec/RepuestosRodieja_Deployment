# Local `main` handoff after epic summarize (100%)

## Intent

When an epic is at **100%** (`summarize`, checklists done, Production landed, Docker DBs refreshed), the agent **does not** run `git add` / `git commit` / `git push` on Local `main`. It prints a **KEBOCA-style handoff package** for the human.

Reference format: `AprendizajeKEBOCA/markDownImportantes/git-user-handoff.md`.

## When

- Board epic progress is **100%** (all tickets in `summarize`, checklists complete)
- Production smoke OK
- **Production smoke already OK**, and **Local `main` already contains** the same land unit (merged `feature/{n}-{slug}` or release + pushed) — see `production-smoke-before-local-main.md` + `local-prod-product-parity.md`. Do **not** merge Local `main` before Prod smoke; do **not** hand off while product lives only on the feature worktree.
- Ephemeral `feature/*` deleted **immediately after** that merge + push (Local `git branch` = only `* main`) — `delete-ephemeral-feature-after-land.md`
- Any remaining board / harness / rules leftovers on Local `main` to publish

## Order (mandatory — do not reorder)

0. **Parity gate** — confirm Local `main` has the feature paths (e.g. new `0.database/DB/07_*.sql`). If not, merge `feature/{n}-{slug}` into Local `main` **first** (propose or, when the human asks to align Local↔Prod, run merge+push), then continue.
1. **Lead-in** — short prose: what finished, what was verified, what stays open
2. **`git status`** — full real output in a fence (from Local checkout). Optional `git diff --stat`
3. **Proposed git one-liner** — single fenced block the human runs after review for leftover docs. **Paths must match the human’s cwd** (if they are already in `repuestosRodieja_Local`, do **not** prefix `cd "1. Local/repuestosRodieja_Local"` or relative paths that nest that folder again). Prefer absolute paths for scripts outside git. If the feature is not on Local `main` yet, the one-liner **must** start with `git merge feature/{n}-{slug}` when that branch exists on Local (batch `release/{}` is Prod-remote only — see `local-prod-product-parity.md`). **Never execute** unless the human explicitly asks to align/publish Local `main`. Typical when only docs remain **and cwd is already Local**:

```bash
git add .cursor .docs/board .linear && git commit -m "#ROD-0: Close promote-pipeline epic — board 100%, next-release columns, GUI export docs" && git push origin main
```

4. **Manager summary** — one fence, first person, smoke walkthrough ending with **You can confirm it doing the following:**
5. **GitHub PR / Description block** — Summary + File|Why table (every path from status) + Test plan checkboxes

## Exclusions

- Do **not** stage `_linear/` (legacy cloud Linear). Keep it in `.gitignore`.
- Do **not** stage secrets (`.env`, credentials).
- Deployment-only docs under `RepuestosRodieja_Deployment/.agents/` are a **separate** repo/handoff if dirty.

## Relation to mid-epic git

| Moment | Actor |
|--------|--------|
| Ticket / `feature/{n}-{slug}` via worktrees | Agent may `worktree-finish` / `worktree-push` per Local `.ai/rules/git-user-handoff.md` |
| Local **`main`** after epic **summarize 100%** | **Human only** — agent proposes KEBOCA package |

## Related

- Skill: `.agents/skills/local_main_handoff/SKILL.md`
- Rules: Local `.cursor/rules/local-main-handoff.mdc`, `human-smoke-instructions.mdc`
- `cut_next_release` step after `summarize`
