# Production DB export (Repuestos)

Repuestos Rodieja does **not** have Contable’s admin UI export. Agents guide a human dump → dated `.sql.gz` → import into the four local Docker schemas.

## Rules

1. One human action per message (`.agents/specs/human-smoke-instructions.md`).
2. Do not open Contable URLs (`contabilidad.tuprimernegocio.org`) for this factory.
3. Do not open a fake Repuestos `/configuracion/ajustes` path.
4. Schema name is **`repuestos_rodieja`** on RDS; local copies are `repuestos_rodieja`, `repuestos_rodieja_development`, `repuestos_rodieja_stage`, `repuestos_rodieja_uat`.
5. Never import into RDS from this skill.
6. Prefer an existing dated dump on the PC before asking for a live EC2 dump (memory risk on `t3.small`).

## Related

Skill: `production_db_export_gui`. Bootstrap: `bootstrap_local_environments`.
