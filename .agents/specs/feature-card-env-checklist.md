# Feature-card env checklist (auto-mark on move)

## Problem

`feature/{n}-{slug}` board cards used the product-ticket checklist (`Implement` / `Verify locally`). Agents moved the card through `smoke-local` → `qa-*` → `production` without marking boxes, so the panel stayed at **0/N** even when History showed env hops.

## Who uses which checklist

| Card | Checklist | How marks happen |
|------|-----------|------------------|
| Product tickets (database/backend/frontend/…) | `Implement` → `Verify locally` | Manual sequential `board.mjs checklist <id> n` |
| **`feature/{n}-{slug}`** (orchestrator) | Nine env milestones below | **`board.mjs move` auto-syncs** (catch-up). Repair: `checklist-sync <id>` |

## Feature checklist (fixed order, English)

1. Feature card formed (at/after integrate → `local-ready` / early columns)
2. Local feature smoke OK (`smoke-local` → `qa-development`)
3. Development QA OK (`qa-development` → `qa-stage`)
4. Stage QA OK (`qa-stage` → `qa-uat`)
5. UAT smoke OK (leave `qa-uat` after human approve)
6. Ship-vs-batch done (`next-release` hold **or** ship-alone → `production`) — mandatory gate after every UAT
7. Batch release UAT OK (or skipped — ship-alone) — marks on enter **`production`**
8. Production land OK (`production` → `completed`)
9. Landed / summarize ready (`completed` → `summarize`, or on enter `summarize`)

Stable labels live in Local `.linear/scripts/lib/checklist.mjs` as `FEATURE_ENV_CHECKLIST_ITEMS`. Template: `.linear/templates/feature-issue.md`.

Item **6** mirrors `.agents/specs/single-vs-batch-production-land.md`. Item **7** mirrors `.agents/specs/release-uat-smoke.md` (batch `release-uat` smoke, or auto-covered when ship-alone enters `production`).

## Column → items marked (catch-up)

On a successful **forward** `move` of a feature card, sync marks **all** items whose milestone is already satisfied by the **destination** column:

| Destination column | Items marked (inclusive) |
|--------------------|--------------------------|
| `local-ready`, `smoke-local`, `doing`, `testing`, `backlog` | 1 (formed) when card exists |
| `qa-development` | 1–2 |
| `qa-stage` | 1–3 |
| `qa-uat` | 1–4 |
| `next-release` or `release-uat` | 1–6 |
| `production` | 1–7 |
| `completed` | 1–8 |
| `summarize` | 1–9 |

History line example: `checklist synced to column qa-uat (items 1–4)`.

Auto-sync may mark several boxes in one move (intentional catch-up). That is **not** exposed as CLI `checklist 1,2,3` (batch still forbidden for manual marks).

## Enforcement

`board.mjs move` calls `syncFeatureChecklist` for a `feature/…` card and writes History `checklist synced to column <id> (items 1-N)`. A move that leaves those boxes open did not sync. Before the next hop, from Local `.linear/`:

```bash
node scripts/board.mjs checklist-sync <FEATURE-ID>
```

That rewrites the boxes to the card’s **current** column (`production` → items 1–7, including ship-alone skipping batch UAT). It does not move the card. Item 8 stays open until Production land leaves `production`.

## Detection

A card is a feature card when:

- `title` matches `^feature/` (case-insensitive), **or**
- `role` is `orchestrator` and title matches `^feature/`

`issue create` with `--role orchestrator` or a `feature/…` title uses the feature template, not Implement/Verify.

## Evidence vs auto-check

Auto-check records **board progress**. It does **not** replace human smoke truth or agent QA. Each human-confirmed smoke step is `evidence` on the feature card before the next instruction — `.agents/specs/smoke-evidence-in-summary.md`. Never invent `human-authorized` because a box is checked.

## Env QA failure

If the feature is rewound per `.agents/specs/env-qa-failure-recovery.md` (column moves backward), re-run sync against the new column so later hop items become unchecked again (sync sets marks from destination only — rewrite checklist section to the template state for that column). Do not leave UAT-checked boxes after a rewind to `smoke-local`.

## Repair (in-flight wrong template)

If a feature card still shows Implement/Verify:

1. Replace the Checklist section with the feature template (or recreate via skill **`feature_card_env_checklist`**).
2. `node scripts/board.mjs checklist-sync <id>` from Local `.linear` (marks to current column without moving).

## Related

- `.agents/skills/feature_card_env_checklist/SKILL.md`
- `.agents/skills/deploy_environment_feature/SKILL.md`
- `.agents/specs/board-column-order.md`
- `.agents/specs/promote-unified-feature.md`
- `.agents/specs/release-uat-smoke.md`
- Local: `.linear/scripts/lib/checklist.mjs`, `.linear/templates/feature-issue.md`
