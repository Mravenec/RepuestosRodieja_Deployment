# Production pre-land DB backup (Repuestos)

Before Production `main` land / EC2 restart with a new JAR (required for DDL, recommended always):

1. Ask the human for a **dated** Production dump of schema `repuestos_rodieja` already on this PC, **or** guide a careful dump (skill `production_db_export_gui`).
2. Confirm filename contains a timestamp and size > 0.
3. Keep that file until Prod smoke OK (rollback / Docker refresh input).

Do **not** open Contable admin URLs or invent Repuestos `/configuracion/ajustes`.

| This backup is | Not |
|----------------|-----|
| Safety copy of RDS before land | An undo button for DDL already applied without a prior dump |
| Input later for local Docker refresh | Something agents can pull from RDS themselves |
