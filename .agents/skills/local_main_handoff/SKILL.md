---
name: local_main_handoff
description: >-
  After an epic hits 100% summarize (Production landed, DBs refreshed), print a
  KEBOCA-style Local main handoff: git status, one-line add/commit/push proposal,
  manager smoke note, and GitHub description. Never run git add/commit/push on
  Local main for the human.
---

# Local main handoff (post-summarize)

## Language

English only under `RepuestosRodieja_Deployment/.agents/`.

## When

Epic board **100%**, all tickets in `summarize`, Production confirmed, four Docker DBs refreshed — and Local `repuestosRodieja_Local` still has uncommitted board/harness/docs **or** still needs `feature/{n}` merged into Local `main`.

## Do

1. `cd` into `1. Local/repuestosRodieja_Local`
2. **Parity only after Production smoke OK** (`.agents/specs/production-smoke-before-local-main.md` + `local-prod-product-parity.md`): Local `main` receives the **same land unit** as Production. **Do not** merge Local `main` before human Prod smoke. Do not say aligned until that unit is on Local `origin/main` **after** that gate.
3. Run **read-only** `git status` (and `git diff --stat` if useful)
4. Ensure `_linear/` and `.worktrees/` are not proposed for add
5. Print the full package from `.agents/specs/local-main-handoff.md` (lead-in → status → one-liner → manager → GitHub description)
6. Lead with **Run this command:** as a *proposal*; **do not execute** unless the human explicitly asks to align/publish Local `main`
7. After merge is on Local `main` **and pushed**: delete ephemeral `feature/*` **immediately** (worktree + `git branch -D` + `git push origin --delete`). Spec: `delete-ephemeral-feature-after-land.md`.
8. **Verify** Local `git branch` shows **only** `* main` before calling the epic closed / printing a “aligned” handoff.

## Do not

- `git add` / `git commit` / `git push` on Local `main` unless the user explicitly says to commit/push/align
- Hand off “aligned with Production” while the feature exists only on `+ feature/…`
- Leave `feature/{n}-{slug}` or `.worktrees/{n}-{slug}/` after Local push — that is an unfinished land
- Include `_linear/`, `.worktrees/`, `.env`, or credentials in the proposal
- Mix deployment-repo `.agents` changes into the Local one-liner (separate handoff if needed)

## One-liner shape

```bash
git merge feature/{n}-{slug} && git add .cursor .docs/board .linear 0.database 1.backend 2.frontend && git commit -m "#ROD-<n>: <short why>" && git push origin main
```

If the feature is already merged and only docs remain: `git add .cursor .docs/board .linear && git commit -m "…" && git push origin main`.
