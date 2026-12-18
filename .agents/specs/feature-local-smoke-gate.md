# Spec: Local feature smoke gate (hard stop before any environment)

## Rule

**No environment hop** (`qa-development`, `qa-stage`, `qa-uat`, merge into `features/{development,stage,UAT}`, Production land) until:

1. Product tickets are integrated into **`feature/{n}-{slug}`** (`worktree-integrate`).
2. **`git worktree list` / `git branch` show no `ticket/{n}-{slug}/*`** — only `_epic` on `feature/{n}-{slug}` (or the published feature branch).
3. The board card **`feature/{n}-{slug}`** is in **`smoke-local`**.
4. The human has **explicitly approved** Local smoke of that **integrated** feature from **`_epic`** on Local **8082/5173** in this conversation (reply after the smoke instruction).
5. Only then may the agent move the feature card **`smoke-local` → `qa-development`** and touch Development.

## What counts as Local feature smoke

| Counts | Does **not** count |
|--------|---------------------|
| Smoke after integrate, from `.worktrees/{n}-{slug}/_epic`, ports 8082/5173 | Export / UI checks done on a **`ticket/…`** worktree |
| Human message confirming the smoke outcome (e.g. downloaded `LOCAL_….sql.gz` **after** integrate) | Agent inventing `--reason "human-authorized: …"` without a human approve in-thread |
| Board card still on `smoke-local` until that human approve | “We already exported earlier while tickets were open” |

## Forbidden for agents

1. Move **`feature/{}`** into **`qa-development`** (or later) before the human approves Local feature smoke.
2. Merge / copy / patch the feature into **`2. development`**, **`3. stage`**, or **`4. UAT`** while the feature card is still in **`smoke-local`** / **`local-ready`**.
3. Use `--force --reason "human-authorized: …"` to leave **`smoke-local`** unless the human’s **latest** reply clearly approved that Local feature smoke.
4. Treat pre-integrate ticket smoke or a dump from a ticket checkout as the feature Local smoke.
5. Start Stage/UAT/Production work because Dev already has a premature commit — **revert or leave Dev dirty** until the gate passes; do not continue the pipeline.

## Required `--reason` shape (only after real human approve)

```text
human-authorized: Local feature smoke OK on _epic — <what human confirmed>
```

If the human has not said the smoke passed, **stop** and give one smoke instruction (`.agents/specs/human-smoke-instructions.md`).

Each confirmed step of that smoke is recorded on the feature card before the next instruction, so `/api/epic/{n}/summary` shows it — `.agents/specs/smoke-evidence-in-summary.md`.

## Related

- `promote-unified-feature.md` — column order  
- `board-column-order.md` — feature card path  
- `ticket-worktrees-required.md` — tickets → integrate first  
- Skill `deploy_environment_feature` — must not run hops before this gate  
- Harness `repuestos-pipeline.mjs` — blocks `smoke-local` → env without `human-authorized`
