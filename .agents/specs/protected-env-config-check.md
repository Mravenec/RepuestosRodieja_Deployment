# Protected environment config check

## Intent

Promote merges are manual. Wrong tips overwrite Docker ports/DBs or leak Local JDBC onto Production. Agents **must** verify destination protected files after every promote hop and before Prod land.

## Protected files (destination wins on conflict)

Same list as `AGENTS.md`:

- `1.backend/repuestos/src/main/resources/application.properties`
- `1.backend/repuestos/src/main/java/com/t1negocio/repuestos/config/CorsConfig.java`
- `2.frontend/repuestos/vite.config.ts`

## Mandatory check

From Local checkout (Deployment root auto-detected):

```bash
node .linear/scripts/verify-env-protected.mjs
node .linear/scripts/verify-env-protected.mjs --env uat
node .linear/scripts/verify-env-protected.mjs --env production
```

Exit **1** → stop; restore destination `HEAD` for protected files (or repair tip). Do not continue Dev→Stage→UAT→Prod until green.

`DEPLOYMENT_ROOT` may point at the factory root if the script is not run from the usual Local path.

## Expected markers (summary)

| Env | `server.port` | JDBC schema | Vite port | Vite proxy | CORS Vite origin |
|-----|---------------|-------------|-----------|------------|------------------|
| Local | 8082 | `repuestos_rodieja` (Docker) | 5173 | 8082 | 5173 |
| Development | 8087 | `repuestos_rodieja_development` | 5174 | 8087 | 5174 |
| Stage | 8088 | `repuestos_rodieja_stage` | 5175 | 8088 | 5175 |
| UAT | 8089 | `repuestos_rodieja_uat` | 5176 | 8089 | 5176 |
| Production | 8082 | RDS + `repuestos_rodieja` | (Netlify) | n/a | `https://repuestos.tuprimernegocio.org` |

Production must **not** use `jdbc:mariadb://127.0.0.1` / `localhost`. Board ports stay **47481 / 47482** (never Contable 47381 / 47382).

## Related

- Spec: `local-prod-product-parity.md`
- Skills: `deploy_environment_feature`, `cut_next_release`, `bootstrap_local_environments`
