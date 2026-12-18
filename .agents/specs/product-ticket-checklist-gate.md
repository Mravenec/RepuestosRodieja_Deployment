# Spec: product-ticket checklist hard gate (all agents)

## Intent

Soft rules (`board-checklist-order`, etc.) are not enough: some agents (e.g. Antigravity) move tickets without marking checklist items. **Enforcement lives in `board.mjs` + `repuestos-pipeline` harness**, so Cursor, Claude Code, Antigravity, Codex, and any other tool that uses the board CLI behave the same.

## Scope

| Card | Gate |
|------|------|
| **Product tickets** (database/backend/frontend/…) | Hard checklist checks below |
| **`feature/{n}-{slug}`** | Env checklist **auto-sync** on `move` — not this gate (`feature-card-env-checklist.md`) |

## Rules (enforced)

| Move | Requirement |
|------|-------------|
| `doing` → `testing` | Every checklist item whose text does **not** start with `Verify` must be `[x]` (typically **Implement**) |
| → `local-ready` (incl. `worktree-finish`) | **Entire** checklist `[x]` |
| → `done` | Already required complete checklist (`canMoveToDone`) |

On failure, CLI exits with a message naming the next `checklist <id> n` to run. Agents must mark then retry — not invent progress.

## Bypass

Only `--force` **and** `--reason "human-authorized: …"` (real human approve). Do not invent authorization to skip marks.

## Implementation

- `1. Local/.../.linear/scripts/lib/checklist.mjs` → `productTicketChecklistGate`
- `1. Local/.../.linear/harness/repuestos-pipeline.mjs` → `canAdvanceColumn` + `canMoveToTesting`

## Related

- `.agents/specs/feature-card-env-checklist.md` (feature cards)
- Local rules: `board-checklist-order.mdc`, `linear-checklist-secuencial.mdc`
