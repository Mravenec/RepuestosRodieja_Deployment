# Spec: Delete ephemeral `feature/*` after land (Local checkout = `main` only)

## Hard rule

After **Production smoke OK** + **Local `main` merge + push** + `summaries/land.json` (**Landed Local** + **Landed Prod**):

1. Agents **must** remove the landed epic’s ephemeral Local `feature/{n}-{slug}` **in the same session** — do not wait for the human to notice a leftover `+ feature/…`.
2. **Done when** Local `git branch` shows **only** `* main` (no `feature/{n}-{slug}`, no `+` worktree pointer for that epic).
3. Also delete `origin/feature/{n}-{slug}` and the Local `.worktrees/{n}-{slug}/` tree (after stopping processes that lock it).

Never delete `features/development`, `features/stage`, or `features/UAT`.

## Why

Leaving `feature/{n}-{slug}` after both mains have the unit confuses `git branch`, land inference, and the next epic. The board land badges must come from `land.json` / main history — **not** from the feature branch still existing.

## Order (do not reorder)

```text
Prod smoke OK
→ merge same unit → Local main → push
→ write land.json (both sides landed)
→ stop Local servers locking the worktree (often 8082 / 5173)
→ git worktree remove --force .worktrees/{n}-{slug}/_epic  (or prune + rmdir)
→ git branch -D feature/{n}-{slug}
→ git push origin --delete feature/{n}-{slug}
→ verify: git branch  →  only * main
→ then completed / summarize / local_main_handoff leftovers
```

## Windows note

`worktree remove` can fail with `Invalid argument` while Java/npm still hold files under `.worktrees/…`. Kill listeners on the feature ports first, then remove / `rmdir /s /q`, then `git worktree prune`.

## Forbidden

1. Closing an epic / saying “landed” while Local still lists `feature/{n}-{slug}` or `+ feature/…`.
2. Deleting `feature/*` **before** Local `main` has the post–Prod-smoke merge (unless the human abandons Local parity).
3. Deleting immortal `features/{development,stage,UAT}`.

## Related

- `production-smoke-before-local-main.md`, `local-prod-product-parity.md`, `epic-land-badges.md`
- Skills: `deploy_environment_feature`, `cut_next_release`, `local_main_handoff`, `epic_land_badges`
- Local rule: `.cursor/rules/delete-ephemeral-feature-after-land.mdc`
