# Spec: Última importación local timezone (business country)

## Rule

The **second** line under Ajustes → Base de datos → Última importación is the **business / import country** wall clock, **not** the agent’s or user’s OS/browser IANA zone.

| Line | Source |
|------|--------|
| UTC | Dump filename `yyyyMMdd_HHmmss` stamp (preferred) or `importedAt` ISO, formatted in `UTC` |
| Local | Fixed **`America/Costa_Rica`**, label **Costa Rica** (`IMPORT_LOCAL_*` in `DatabaseImportExportTab.js`) |

## Forbidden

- Using `Intl.DateTimeFormat().resolvedOptions().timeZone` (or “tu zona · America/Guatemala”) for that local line.
- Hard-coding another country without an explicit product decision / epic.

## Related

- Local rule: `1. Local/.../.cursor/rules/database-import-export.mdc`
- Feature history: epic 4 (UTC + dual lines) → epic 6 (Costa Rica instead of viewer TZ)
