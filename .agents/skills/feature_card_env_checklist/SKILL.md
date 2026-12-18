---
name: feature_card_env_checklist
description: >-
  Create or repair feature/{n}-{slug} board cards so they use the seven-item
  env milestone checklist (not Implement/Verify), and sync marks to the current
  column. Use after worktree-integrate, when a feature card shows 0/N with ticket
  items, or when env hops moved without checklist updates.
---

# Feature-card env checklist

## Language

English only under `RepuestosRodieja_Deployment/.agents/`.

## When

- Creating the orchestrator board card **`feature/{n}-{slug}`** after `worktree-integrate`
- Repairing an in-flight feature card that still shows **Implement / Verify locally**
- After env hops if the panel still shows **0/N** despite History moves (run `checklist-sync`)

Canonical contract: `.agents/specs/feature-card-env-checklist.md`.

## Create

From Local `.linear/`:

```bash
node scripts/board.mjs issue create <epic> --title "feature/{n}-{slug}" --role orchestrator
```

`issue create` detects `orchestrator` / `feature/…` titles and uses `templates/feature-issue.md` (seven env items). Do **not** hand-edit Implement/Verify onto a feature card.

## After each env `move`

`board.mjs move` **auto-syncs** the feature checklist to the destination column (catch-up) and adds History `checklist synced to column <id> (items 1-N)`. Agents do not need a separate `checklist <id> n` for env hops. If the panel still shows those boxes open after a move, stop and run `checklist-sync` before the next hop. Each human-confirmed smoke step is `evidence` on the feature card before the next instruction — `.agents/specs/smoke-evidence-in-summary.md`. Human gates still require real approve + `human-authorized` where the harness demands it.

## Repair (wrong template or stuck 0/N)

1. Ensure the card body Checklist section matches `templates/feature-issue.md` (replace ticket items if needed).
2. From Local `.linear/`:

```bash
node scripts/board.mjs checklist-sync <FEATURE_ID>
```

That marks items satisfied by the card’s **current** column without moving it (e.g. `qa-uat` → items 1–4; `next-release` → items 1–6 including ship-vs-batch).

## Related

- Skill **`deploy_environment_feature`** — promote hops; expect checklist to track columns after each `move`
- Specs: `feature-card-env-checklist.md`, `board-column-order.md`, `promote-unified-feature.md`
