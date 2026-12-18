# Spec: one board ticket = one Local worktree (required)

## Hard gate (product code)

Before any agent edits product code (`0.database`, `1.backend`, `2.frontend`) for a board ticket:

```text
node .linear/scripts/board.mjs next
node .linear/scripts/board.mjs claim <ISSUE_ID> --agent <name>
node .ai/scripts/worktree-add.mjs <ISSUE_ID>
# implement ONLY inside:
#   1. Local/repuestosRodieja_Local/.worktrees/{n}-{slug}/{ISSUE_ID}
# on branch ticket/{n}-{slug}/{ISSUE_ID}
```

| Must | Must not |
|------|----------|
| One folder `.worktrees/{n}-{slug}/{ISSUE_ID}` per active ticket | Implement on Local `main` |
| `worktree-finish` → board **`local-ready`** (AI testing done) | Implement on `_epic` **before** all product tickets are `local-ready` + `worktree-integrate` |
| Keep `ticket/{n}-{slug}/*` until integrate | Create / push `feature/{n}-{slug}` mid-ticket and dump all layers into `_epic` |
| Move `doing` → `testing` → **`local-ready`** **per ticket** (agent) | Put product tickets in **`smoke-local`** or **`qa-*`**; jump with `claimed_at: null` / no ticket folder |

## Human smoke (feature only)

There is **no** human smoke per ticket. When **every** product ticket is **`local-ready`**:

1. `worktree-integrate` → creates/updates `feature/{n}-{slug}` and **prunes** every `ticket/…` folder + branch  
2. Board card **`feature/{n}-{slug}`**  
3. Human **`smoke-local` once** on Local from `_epic` (8082/5173)  
4. Then env hops (`qa-*`) on that feature only  

Canonical: `promote-unified-feature.md`. Local worktree mechanics: product repo `.ai/rules/worktrees.md` + `.ai/scripts/worktree-*.mjs`.

## Recovery if an agent skipped ticket worktrees or smoked tickets as the feature

1. **Stop** promoting / treating ticket checkouts as the release unit.  
2. Move product tickets to **`local-ready`** (from `testing` / mistaken `smoke-local`) once AI work is committed.  
3. Preserve a patch / commit SHA, then `worktree-integrate` + feature card.  
4. Credit **one** human Local smoke on the feature (e.g. confirmed `LOCAL_….sql.gz` download), then `qa-development`.

## Deployment agents

`RepuestosRodieja_Deployment/.agents/` skills that talk about Local implementation (**bootstrap**, **deploy**, **promote**) must point here. Promote skills start **after** tickets are `local-ready`, tickets are pruned, and the **feature** passed Local `smoke-local`.
