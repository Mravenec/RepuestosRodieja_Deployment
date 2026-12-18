# Spec: private.board epic colors stay with the epic

## Rule

Each epic’s `meta.yaml` `color` is the **only** source for that epic’s list dot, progress ring, and (when relevant) card tint. Colors do **not** migrate between epics.

| Epic | Example |
|------|---------|
| `5-restore-export-prefix-status` | `#c2410c` |
| `6-import-tz-costa-rica` | `#0f766e` |

New epics: `board.mjs epic create` rotates a palette (or `--color`).

## UI / API pitfalls (fixed)

1. **Eager git land inference** on every `/api/epics` poll evaluated `inferLocalLanded` / `inferProductionLanded` even when `land.json` already said `landed` → slow/hung API → poll pile-up → UI looked like rows “changed”. **Fix:** skip infer when file side is already explicit (`land-status.mjs`).
2. Progress ring is **always yellow** (`#eab308`) for every epic. Epic identity is the **left dot** (`meta.color`), not the ring.

## Related

- Local rule: `.cursor/rules/private-board.mdc`
- Scripts: `.linear/scripts/lib/land-status.mjs`, `.linear/ui/src/App.jsx`
