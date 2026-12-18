# EC2 Production commands (Repuestos Rodieja)

Agents **do not SSH**. Guide the human **one command per message** with effect + risk.

The public UI is **Netlify** (`https://repuestos.tuprimernegocio.org`). EC2 runs the **Java API** on port **8082** via systemd unit **`repuestos-rodieja.service`**. `git reset --hard origin/main` updates the whole repo on disk; `mvn package` builds the JAR the unit runs.

Typical checkout on the host: `/home/ec2-user/repuestos-rodieja`.

## Confirm tip before restart

**Qué hace:** shows `server.port` and JDBC URL on disk (no restart).  
**Qué no hace:** does not change RDS or Netlify.  
**Riesgo:** none. Expected: `8082`, RDS host, schema `repuestos_rodieja`.

```bash
grep -E 'server\.port|spring\.datasource\.url|app\.public\.api-base' /home/ec2-user/repuestos-rodieja/1.backend/repuestos/src/main/resources/application.properties
```

## Pull + rebuild (human only when landing)

Guide pull/reset and `mvn -q -DskipTests package` from `1.backend/repuestos` in separate messages when needed. Never invent credentials.

## Restart + local health

**Qué hace:** reloads the live API and checks whether it answers on port 8082.  
**Qué no hace:** does not touch RDS or Netlify.  
**Riesgo:** short API downtime while systemd restarts.

```bash
sudo systemctl restart repuestos-rodieja.service; sleep 8; systemctl is-active repuestos-rodieja.service; curl -s -o /dev/null -w 'local:%{http_code}\n' --max-time 10 http://127.0.0.1:8082/health
```

| Piece | Meaning |
|-------|---------|
| `sudo systemctl restart repuestos-rodieja.service` | Restarts the Production Java process with the new JAR |
| `systemctl is-active …` | Must print **`active`** |
| `curl … 127.0.0.1:8082/health` | Local HTTP probe; prints `local:NNN` |

If `active` + `local:000` / timeout: wait and re-curl (still booting) — do not restart again immediately:

```bash
sleep 15; systemctl is-active repuestos-rodieja.service; curl -s -o /dev/null -w 'local:%{http_code}\n' --max-time 15 http://127.0.0.1:8082/health
```

## Sibling product

Contable on the same host uses **`rodieja-contable.service`** / port **8081**. Do not restart Contable when landing Repuestos, and do not use Contable curl ports here.
