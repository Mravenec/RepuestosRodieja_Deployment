---
name: epic_land_badges
description: >-
  After Local and/or Production main receive a feature or release, write
  epics/{n}-{slug}/summaries/land.json so the board shows Landed Local /
  Landed Prod (not Not landed after feature branch delete).
---

# Epic land badges (Local + Production)

## Language

English only under `RepuestosRodieja_Deployment/.agents/`.

## When

- After merging the land unit into **Local `main`** and/or **Production `main`**
- Before deleting ephemeral `feature/{n}-{slug}`
- When the UI still shows **Not landed** for a finished epic

## Do

1. Write `1. Local/repuestosRodieja_Local/.linear/epics/{n}-{slug}/summaries/land.json`:

```json
{
  "local": { "status": "landed", "merge_commit": "<local-main-sha>", "smoke_ok": true },
  "production": { "status": "landed", "merge_commit": "<prod-main-sha>", "smoke_ok": true },
  "status": "landed",
  "smoke_ok": true
}
```

2. If only one side landed, set that side to `landed` and leave the other unset / pending.
3. Spec: `.agents/specs/epic-land-badges.md`.

## After both badges are landed

Delete ephemeral Local `feature/{n}-{slug}` **in the same session** (worktree + branch + origin). Land is unfinished while `git branch` still lists that feature — `.agents/specs/delete-ephemeral-feature-after-land.md`.

## Do not

- Rely only on `origin/feature/…` existing after delete
- Show a single vague “Landed” when Local and Production can disagree
- Skip deleting `feature/*` after both mains + `land.json` are done
