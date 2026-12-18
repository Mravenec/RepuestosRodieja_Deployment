# RepuestosRodieja software factory (any agent)

You are working in the **deployment workspace** for Repuestos Rodieja — a multi-checkout promote pipeline (Local → Development → Stage → UAT → Production), not a single app repo.

**Sibling factory:** `RodiejaContable_Deployment` is a separate product. Do not share board ports, Docker DB names, or backend/frontend ports with Contable.

## Start here

1. Read **`.agents/AGENTS.md`** (full workflow, branch policy, human gates).
2. After a fresh clone / unproven Docker or board: follow skill **`.agents/skills/bootstrap_local_environments/SKILL.md`**.
3. Nested product checkouts (`1. Local/…`, `2. development/…`, … `5. Produccion/…`) are **gitignored** here — clone them separately (see bootstrap). Do not invent remotes or credentials.
   - This Deployment repo only tracks **empty environment shells** (`.gitkeep`). After clone you still `git clone` / worktree Local + Production (and Dev/Stage/UAT from Prod).

## Remotes

| Folder | GitHub |
|--------|--------|
| `1. Local/repuestosRodieja_Local` | `https://github.com/Mravenec/repuestosRodieja_Local` |
| `5. Produccion/repuestosRodieja` | `https://github.com/Mravenec/repuestosRodieja` |
| Dev/Stage/UAT worktrees | Same Production repo, branches `features/{development,stage,UAT}` |

## Board (private.linear)

Lives inside **Local** (`.linear/`), **not** Contable’s board. Default UI ports **47481 / 47482** (Contable uses 47381 / 47382).

## Hard stops (do not skip)

- No Dev/Stage/UAT until human Local feature smoke OK.
- Ask ship-alone vs `next-release` after every UAT; wait for the answer.
- No Local `main` merge until Production smoke OK.
- Agents do **not** SSH to EC2/RDS; guide the human (one command / one URL per message).
- Never overwrite Production protected configs with Local Docker values.
