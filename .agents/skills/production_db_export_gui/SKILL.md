---
name: production_db_export_gui
description: >-
  Guide a human Production database dump for Repuestos Rodieja into a dated
  .sql.gz for the four local Docker DBs. This product has no Contable-style
  admin “Exportar” UI — prefer a dump the human already keeps, then a careful
  EC2/RDS dump only if needed. Never import into RDS.
---

# Production DB export (Repuestos)

## Language

English only under `RepuestosRodieja_Deployment/.agents/`.

## When

- Pre-land backup (DDL / recommended always) — `.agents/specs/production-pre-land-db-backup.md`
- After Production smoke / land (refresh four local Docker DBs)
- During `bootstrap_local_environments`
- Whenever local Docker DBs must match Production data

## Non-negotiables

1. Agents never SSH to EC2/RDS. Guide the human one step per message.
2. **This app does not ship Contable’s Configuración → Base de datos → Exportar UI.** Do **not** open `contabilidad.tuprimernegocio.org` or invent `/configuracion/ajustes` on Repuestos.
3. Prefer a **dated** dump the human already has: `repuestos_rodieja_yyyyMMdd_HHmmss.sql.gz`.
4. Never import the dump into RDS — only into local Docker schemas `repuestos_rodieja{,_development,_stage,_uat}`.
5. Contable dumps (`sistema_vehicular*`) must never be loaded into Repuestos schemas (and vice versa).
6. Warn that a live `mariadb-dump` on the small shared EC2 can spike memory — keep it light and one command at a time.

## Steps (stop after each; wait for human)

1. Ask whether they already have a dated Production dump for **Repuestos** on this PC. If yes, confirm path + size > 0 + timestamp in the filename, then jump to import.
2. If not: ask how they normally dump `repuestos_rodieja` on RDS (existing script, GUI tool, or EC2). Do not invent a Contable admin URL.
3. Only if they choose EC2: one **Run this command:** message with effect/risk, dump schema `repuestos_rodieja` only, gzip to a dated name, then download to the PC.
4. Import into the four Docker DBs using Local scripts under `0.database/scripts/` (`ensure_db.py` / `setup_db.py` patterns the human already uses). Prefer existing team scripts over inventing a Contable `import_envs_from_dump.py` if it is missing here.
5. Verify each schema exists and Local/Dev/Stage/UAT `application.properties` still point at the correct `repuestos_rodieja_*` name.

## Spec

`.agents/specs/production-db-export-gui.md`
