# Spec: next-release push handoff + pull sync

## Intent

When a `feature/{n}-{slug}` parks in **`9. next-release`**, another machine (or a stale clone) must be able to **resume from that exact pipeline point**: board card in next-release, env tips on `features/{development,stage,UAT}`, Local `feature/{}` on origin if still needed.

Two agent skills cover the mirror operations:

| Skill | Direction | When |
|-------|-----------|------|
| **`next_release_push_handoff`** | **Push** save | After human chooses **hold** → card in `next-release` |
| **`next_release_pull_sync`** | **Pull** catch-up | Fresh clone after bootstrap, or existing Deployment workspace told “hay features en next-release / necesito jalar” |

## What must be on GitHub (push handoff)

| Repo | Branch | Contents |
|------|--------|----------|
| `repuestosRodieja` | `features/development`, `features/stage`, `features/UAT` | Feature product tip already merged (promote hops). Verify tips; push only if local ahead. **Never** push Production `main` here. |
| `repuestosRodieja_Local` | `feature/{n}-{slug}` | Feature branch (if not deleted). Usually already pushed at integrate. |
| `repuestosRodieja_Local` | **`main`** | Board epic folder(s) + `.docs/board` snapshot + `.linear` scripts/config/harness if changed + relevant `.cursor/rules` |
| `RepuestosRodieja_Deployment` | **`main`** | Any dirty `.agents/` skills/specs from this session |

Do **not** include jOOQ noise, `be-*.log`, secrets, or Production `main`.

## After park → ask once (push)

Immediately after moving the feature card to **`next-release`** (human hold), the agent **STOPS and ASKS** (one short question, human-smoke pacing):

> ¿Pusheamos el handoff ahora (Deployment + Local board) para que otra máquina / clone pueda partir desde next-release?

- **Yes** → run **`next_release_push_handoff`** (commit + push only with human OK if policy requires; otherwise execute the known two-repo recipe and report SHAs).
- **No / later** → leave a one-line reminder; do not block the board.

Empty next-release after ship-alone → **do not** offer this push (not a hold).

## Pull sync (stale or new machine)

Triggers (any):

- User says features are waiting in next-release / need to pull those changes
- After **`bootstrap_local_environments`**, agent should **`next_release_pull_sync`** once so board + envs match origin
- User asks to align with team next-release state

Steps (agent):

1. `git pull` **Deployment** `main` (factory `.agents/`).
2. `git pull` **Local** `main` (board + harness).
3. In Production checkout / worktrees: `git fetch origin` + fast-forward `features/development`, `features/stage`, `features/UAT` to `origin/…` (keep protected env configs if merge conflicts — destination wins for protected files).
4. Confirm board UI / disk: expected `feature/{}` cards in `next-release` (and `release-uat` if any).
5. Report tips (`git log -1` per env) + board count `next-release=N`.

Do **not** cut a release, land Prod, or invent ship-alone. Do **not** reset `--hard` Production `main` unless the human explicitly asks for something else.

## Clone path (new person)

1. Clone Deployment → **`bootstrap_local_environments`**
2. **`next_release_pull_sync`** (or pull is part of end of bootstrap when origin already has board state)
3. Continue with **`cut_next_release`** when the human is ready (need ≥2 or human OK cut)

## Related

- Skills: `next_release_push_handoff`, `next_release_pull_sync`, `bootstrap_local_environments`, `cut_next_release`, `deploy_environment_feature`
- Specs: `single-vs-batch-production-land.md`, `human-smoke-instructions.md`, `release-uat-smoke.md`
