# Spec: Production smoke OK before Local `main` merge

## Hard rule

**Do not** merge `feature/{n}-{slug}` or `release/{MM.DD}` into **Local `main`** until:

1. That unit is on **Production `main`** (pushed).
2. EC2 is synced / rebuilt / restarted as required for the land.
3. The human has **approved Production smoke** (login + critical path / **land-unit acceptance checks** from specs / `RELEASE.NOTES` — not improvised chat-only criteria) in this conversation. Import/Export: `production-import-export-smoke.md`.

Only then: merge the **same unit** into Local `main` → push → `land.json` → **delete ephemeral `feature/*` in the same session** (verify Local `git branch` is **only** `* main`) → `local_main_handoff` if needed.  
Canonical cleanup: `.agents/specs/delete-ephemeral-feature-after-land.md`.

## Why

| If Local `main` merges too early… | Cost |
|-----------------------------------|------|
| Production smoke fails → strip feature / repair on `feature/{}` | Local `main` already has bad tip; harder rollback / messy history |
| Batch `next-release` needs rework of one feature | Local may already contain a unit that Production will not keep |
| Feature must be removed from Production `main` | Local and Prod diverge in the wrong direction |

Keeping Local `main` behind Production smoke leaves **`feature/{n}-{slug}`** (or the release branch) as the repair surface until Prod is green.

## Order (single feature)

```text
UAT OK → production card
→ pre-land GUI dump
→ land feature/{} → Production main
→ EC2 sync → (DDL if any) → rebuild → restart
→ human Production smoke OK
→ ONLY THEN merge feature/{} → Local main → push
→ land.json → delete feature/* (worktree + local + origin; git branch = only main)
→ completed / summarize
```

## Order (batch `release/{MM.DD}`)

```text
cut release/{MM.DD} → human UAT smoke of combined release
→ pre-land GUI dump → land release → Production main → EC2 → human Production smoke OK
→ ONLY THEN integrate same release unit into Local main
```

## Forbidden for agents

1. Merge into Local `main` immediately after `git push` to Production `main` (before Prod smoke).
2. Claim “both mains landed” / write **Landed Local** while Production smoke is still pending.
3. Delete ephemeral `feature/*` before Local `main` has the post–Prod-smoke merge (unless the human explicitly abandons Local parity).
4. Invent `human-authorized` for Production smoke.

## Related

- `local-prod-product-parity.md` — same unit on both mains **after** this gate  
- `single-vs-batch-production-land.md` — land paths  
- `deploy_environment_feature`, `cut_next_release`, `local_main_handoff`  
- `epic-land-badges.md` — badges after each main is truly landed  
- `delete-ephemeral-feature-after-land.md` — Local `git branch` = only `main` after land  
