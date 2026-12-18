# Epic land badges (Local + Production)

## Intent

The board epic list shows whether each epic’s product unit is on **Local `main`** and/or **Production `main`**. Deleting ephemeral `feature/{n}-{slug}` after merge must **not** flip the badge to **Not landed**.

## UI labels

| State | Badge(s) |
|-------|----------|
| Both mains | **Landed Local** + **Landed Prod** |
| Only Local | **Landed Local** + **Prod pending** |
| Only Production | **Local pending** + **Landed Prod** |
| Neither | **Not landed** (or **On origin** / mid states) |

## Source of truth

1. **`epics/{n}-{slug}/summaries/land.json`** (preferred — write on land)
2. Inference when the file is missing or incomplete:
   - **Local:** `origin/feature/{n}-{slug}` ⊆ `origin/main`, or `git log origin/main --grep={n}-{slug}`
   - **Production:** sibling repo `5. Produccion/repuestosRodieja` — same grep / `RELEASE.NOTES` mentions `feature/{n}-{slug}`

## `land.json` shape

```json
{
  "local": { "status": "landed", "merge_commit": "<sha>", "smoke_ok": true },
  "production": { "status": "landed", "merge_commit": "<sha>", "smoke_ok": true },
  "status": "landed",
  "smoke_ok": true
}
```

`status` overall: `landed` (both), or leave inference to compute `partial` when only one side is set.

## Agent duty

After a successful land (single `feature/{}` or batch `release/{MM.DD}`):

1. Write/update `summaries/land.json` for that epic (Local SHA + Production SHA).
2. Do this **before** deleting ephemeral `feature/*` branches.
3. **Immediately after** `land.json`: delete worktree + local + origin `feature/{n}-{slug}`; **verify** Local `git branch` shows **only** `* main` — `delete-ephemeral-feature-after-land.md`.
4. Refresh / reopen the board UI if badges look stale (API caches ~poll interval).

## Related

- Code: `.linear/scripts/lib/land-status.mjs`, `.linear/ui/src/App.jsx`
- Skills: `deploy_environment_feature`, `cut_next_release`, `local_main_handoff`, `epic_land_badges`
- Spec: `local-prod-product-parity.md`, `single-vs-batch-production-land.md`, `delete-ephemeral-feature-after-land.md`
