# Spec: Record each smoke step in the living summary

## Rule

`GET /api/epic/{n}/summary` (board UI `http://127.0.0.1:47482/api/epic/{n}/summary`) returns the living HTML:

`1. Local/repuestosRodieja_Local/.linear/epics/{n}-{slug}/summaries/{n}-{slug}-beginner.html`

Column **History** and checklist ticks are not the smoke log. Each confirmed step of a human smoke is written on the **feature card** (`feature/{n}-{slug}`) with `board.mjs evidence` in the same turn the human confirms it, before the next smoke instruction.

Applies to **`smoke-local`**, **`qa-uat`**, **`release-uat`**, and **Production smoke**.

## What each entry contains

- **Title** — the check (export name, import wiped rows, reimport restored rows, screen text).
- **Why** — one sentence: what this step proves.
- **Result** — what the human saw, or the command output: file name, size, pass/fail, which rows disappeared or came back.

Do not mark a step passed before the human confirms it. Agent preparation (console seed, a screen change not yet looked at) is labeled preparation, not smoke OK.

## Command

From Local `.linear`:

```bash
node scripts/board.mjs evidence <FEATURE-ID> --title "…" --why "…" --result "…"
```

That refreshes the living HTML. Opening the summary URL must show the new **What was built** window on the feature card.

## Does not count

- Moving the card, or a checklist box with no Evidence window.
- Evidence left only on a ticket file after `worktree-integrate` deleted that branch, when the feature card has none.
- Inventing `human-authorized` because an evidence row exists.

## Related

- `.agents/specs/feature-local-smoke-gate.md`
- `.agents/specs/human-smoke-instructions.md`
- `.agents/specs/feature-card-env-checklist.md`
- Skill `.agents/skills/smoke_evidence_in_summary/SKILL.md`
