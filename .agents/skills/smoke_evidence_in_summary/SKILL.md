---
name: smoke_evidence_in_summary
description: >-
  After each human-confirmed smoke step (smoke-local, qa-uat, release-uat,
  Production), write board.mjs evidence on the feature card so
  /api/epic/{n}/summary shows that step. Use when a smoke reply arrives or
  before the next smoke instruction.
---

# Smoke evidence in the living summary

## Language

English only under `RepuestosRodieja_Deployment/.agents/`.

## When

The human just confirmed one smoke step, or you are about to send the next smoke instruction. Spec: `.agents/specs/smoke-evidence-in-summary.md`.

## Do

From `1. Local/repuestosRodieja_Local/.linear`:

```bash
node scripts/board.mjs evidence <FEATURE-ID> --title "…" --why "…" --result "…"
```

Use the feature card id (`REP-40-2`), not a product ticket. Result text is what they saw: file name, wipe, or restored rows. Then the summary URL shows a **What was built** window.

## Do not

- Treat History or a checklist tick as the record.
- Write the step as passed before they confirm it.
- Leave `smoke-local` because the evidence row exists.
