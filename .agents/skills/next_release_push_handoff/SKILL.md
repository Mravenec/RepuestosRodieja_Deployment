---
name: next_release_push_handoff
description: >-
  After a feature card parks in next-release (human hold), ask once whether to
  push the handoff so another clone can resume. Commits and pushes Deployment
  .agents (if dirty) and Local main board/harness/rules; verifies features/*
  tips are on origin. Use when the user holds for batch, says save/push for
  next-release, or agrees to the post-park push offer.
---

# Next-release push handoff (save for another machine)

## Language

English only under `RepuestosRodieja_Deployment/.agents/`.

## When

- Feature card just moved (or already sits) in **`9. next-release`** after human **hold**
- Human answers **yes** to the post-park push offer, or asks to push/save next-release state

Canonical: `.agents/specs/next-release-sync-handoff.md`.

## Offer (mandatory after park)

Right after park → next-release, **one** short question (human-smoke pacing):

> ¿Pusheamos el handoff ahora (Deployment + Local board) para que otra máquina pueda partir desde next-release?

Wait. If no → stop. If yes → continue below.

## Pre-check

1. Confirm card(s) on disk under `board/9. next-release/`.
2. Confirm `origin/features/{development,stage,UAT}` already contain the feature tip (promote already pushed). If a worktree is **ahead** of origin, push that env branch only (keep protected configs).
3. Confirm Local `feature/{n}-{slug}` is on origin if it still exists.
4. **Exclude** jOOQ regen noise, logs, `.env`, Production `main`.

## Push recipe (two repos)

**1 — Deployment** (`RepuestosRodieja_Deployment` / `main`):

```text
git add .agents
git commit -m "docs: …"   # only if staged changes
git push origin main
```

**2 — Local** (`1. Local/repuestosRodieja_Local` / `main`):

```text
git add .linear .cursor/rules .docs/board
git commit -m "board: park feature/… in next-release (+ harness if any)"
git push origin main
```

Prefer one paste for the human only if they must run git themselves; otherwise the agent runs add/commit/push when the user asked to push / said yes to the offer (same session).

Report SHAs: Deployment `main`, Local `main`, and the three `features/*` tips.

## Do not

- Push Production `main`
- Cut `release/{MM.DD}` or move to `release-uat`
- Offer this after **ship-alone** (no next-release park)

## Related

- Mirror pull: skill **`next_release_pull_sync`**
- Gates: `deploy_environment_feature`, `single-vs-batch-production-land.md`
