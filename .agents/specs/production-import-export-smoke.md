# Production dump / local refresh smoke (Repuestos)

After Production land (or during bootstrap), refresh the four local Docker schemas from a dated Production dump.

1. Obtain dump via skill `production_db_export_gui` (no Contable admin UI).
2. Import into `repuestos_rodieja{,_development,_stage,_uat}` only.
3. Run `verify-env-protected.mjs` — expect Docker JDBC + ports 8082/8087–8089.
4. Optional Local smoke: login + search on `http://127.0.0.1:5173` → API `8082`.

Never import into RDS. Never mix Contable dumps.
