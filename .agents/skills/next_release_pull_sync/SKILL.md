---
name: next_release_pull_sync
description: >-
  Pull Deployment and Local main and fast-forward features/development|stage|UAT
  so a stale or freshly bootstrapped clone matches the team next-release board
  state. Use when the user says features are waiting in next-release, needs to
  pull those changes, or after bootstrap_local_environments on a machine that
  should resume the batch queue.
---

# Next-release pull sync (catch up a clone)

## Language

English only under `RepuestosRodieja_Deployment/.agents/`.

## When

- User: “hay features en next-release / necesito jalar esos cambios / alinear con el equipo”
- After **`bootstrap_local_environments`** on a machine that should see the shared queue
- Before **`cut_next_release`** if the board looks empty but origin should have cards

Canonical: `.agents/specs/next-release-sync-handoff.md`.

## Steps

Work from the Deployment workspace root.

### 1) Factory docs

```powershell
cd <Deployment>
git checkout main
git pull origin main
```

### 2) Local board + harness

```powershell
cd "1. Local\repuestosRodieja_Local"
git checkout main
git pull origin main
```

If `.linear` UI was running, restart it after pull (`npm run ui` from `.linear`) so column config (`release-uat`, etc.) reloads.

### 3) Env product tips (Production repo worktrees)

For each of `2. development`, `3. stage`, `4. UAT` (or primary + worktrees):

```powershell
git fetch origin
git checkout features/<name>
git merge --ff-only origin/features/<name>
```

If ff-only fails: stop and report; do **not** force. Protected-file conflicts → keep destination env configs (same promote rules).

### 4) Verify

- Board: list cards in `9. next-release` (and `10. release-uat` if any). State `next-release=N`.
- Tips: `git log -1 --oneline` for `origin/features/development|stage|UAT`.
- Optional: Local `feature/{n}-{slug}` still on origin for reference.

### 5) Tell the human

One short paragraph: synced; what is waiting; next pipeline step is **`cut_next_release`** when they want (not auto-cut).

## Do not

- Push anything (use **`next_release_push_handoff`** for save)
- Land Production / cut release / invent ship-alone
- `git reset --hard` on Production `main` unless explicitly requested for a different task
- Skip bootstrap on a machine that still has empty `1.`/`5.` shells — run **`bootstrap_local_environments`** first, then this skill

## Related

- Push mirror: **`next_release_push_handoff`**
- Bootstrap: **`bootstrap_local_environments`**
- Cut: **`cut_next_release`**
