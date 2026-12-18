# Human smoke / gate instructions (hard rule)

Applies to **`smoke-local`**, **`qa-uat`**, **ship-vs-batch (after UAT)**, **`release-uat`** (batch release smoke), **Production** (EC2 sync, rebuild, restart, login smoke), **DDL gates**, and **Production DB export GUI**.

## Non-negotiables

1. **Exactly one human action per agent message.** Never stack pull + DDL + rebuild + smoke in the same turn.
2. **At most one short paragraph** of prose (≤ ~4 sentences). No multi-step lists for the human.
3. Lead with **Open this URL:** / **Click:** / **Run this command:** (or a single yes/no ask).
4. Put the **single** URL, click target, or command in **one** fenced block right after. **Paths relative to the human’s current shell cwd** (or absolute). Never nest `1. Local/repuestosRodieja_Local` if they are already there. On Windows imports, prefer full CPython path — not MySQL Shell’s `python.exe`.
5. **`Open this URL:` fence = bare URL only.** Example good fence contents: `https://repuestos.tuprimernegocio.org`. **Forbidden** in that fence: arrows or path crumbs, button names, or multi-step trails. Those are later messages with **`Click:`** only.
6. Wait for the human reply before the next instruction. When they confirm a step, record it on the feature card with `board.mjs evidence` before the next instruction — `.agents/specs/smoke-evidence-in-summary.md`.
7. **UI when the product can; console when it must.**
8. Never a bare URL/command with no lead-in.
9. Approving one **feature** smoke does not approve another feature. Product tickets are not human-smoked.
10. **Local feature smoke** must be on integrated **`_epic`** after `worktree-integrate`. Until the human approves it, agents must not enter `qa-development` or merge into env lines — `.agents/specs/feature-local-smoke-gate.md`. Do not invent `human-authorized` for that gate.
11. **After `qa-uat` OK:** **STOP and ASK** ship-alone vs **`next-release`** batch before any Production `main` push / EC2 — `.agents/specs/single-vs-batch-production-land.md`. UAT OK ≠ ship-alone OK. Empty column 9 ≠ auto-ship. Board moves need the exact harness phrases (`ship-alone` / `hold for next-release`); generic `human-authorized` is rejected.
11b. **After syncing `main` into open work:** **product** (or product-path conflicts) → Local (+ UAT if past UAT). **Docs-only + clean merge** → no re-smoke — `.agents/specs/sync-main-into-open-work.md`.
12. **After hold → `next-release`:** **ASK once** whether to **push handoff** (Deployment + Local board) — `next_release_push_handoff` / `next-release-sync-handoff.md`. Separate message from the ship-vs-batch ask.
13. **After cutting `release/{MM.DD}`:** move cards to **`release-uat`** and run **guided** human UAT smoke of the combined tip before Production `main` / EC2 — `release-uat-smoke.md` / `cut_next_release` / `release_uat_smoke`. Per-feature UAT does not replace it. Ship-alone skips `release-uat`.
14. **Production smoke** must pass before any Local `main` merge — `.agents/specs/production-smoke-before-local-main.md`. Never merge Local `main` when cutting the release or landing Prod.
15. **Explain effect + risk in that same paragraph** when the action touches Production, EC2, RDS/DDL, `git reset --hard`, rebuild/restart, or anything irreversible — plain language for a non-expert. Safe read-only opens (e.g. localhost Ajustes) do not need a risk lecture.

## Required shape for Production / EC2 / DDL commands

The single paragraph **before** the fence must answer all three (short phrases OK):

1. **Qué hace** — plain words (not only the bash flags)
2. **Qué no hace** — e.g. no RDS, no restart, no delete data
3. **Riesgo / downtime** — none / seconds / irreversible

Then **exactly one** of: `Open this URL:` / `Click:` / `Run this command:` + one fence.

## Violations (do not do)

- “Do A, then B, then C” in one message  
- Paste three bash blocks “for later”  
- Long one-liners plus rebuild plus smoke together  
- Asking to choose among multi-step paths in the same breath as commands  
- A Production/EC2/DDL command with **no** plain-language effect/risk sentence  
- Fencing `https://…/ajustes → Base de datos → Exportar` (or any URL + `→` trail) — URL alone; clicks separately  

## Example (good — open Production Ajustes)

Safe read-only open of the public Ajustes page. **Open this URL:**

```text
https://repuestos.tuprimernegocio.org
```

## Example (good — Production sync)

This only refreshes the **whole source folder** on EC2 to match GitHub `main` (FE+BE+docs on disk); it does **not** restart the live app, does **not** touch RDS, and discards only uncommitted local edits in that folder. If anything is unclear, ask before the next step. **Run this command:**

```bash
cd ~/repuestos-rodieja && git fetch origin && git checkout main && git reset --hard origin/main && git log -1 --oneline
```

## Example (good — restart API)

This **restarts** the Production Java API (`repuestos-rodieja.service`), waits briefly, checks systemd says **active**, then curls `127.0.0.1:8082/health` (`local:NNN`). It does **not** touch RDS or Netlify. Short downtime while it restarts. `active` + `local:000` usually means still booting — re-curl, do not restart again yet (see `ec2-production-commands.md`). **Run this command:**

```bash
sudo systemctl restart repuestos-rodieja.service; sleep 8; systemctl is-active repuestos-rodieja.service; curl -s -o /dev/null -w 'local:%{http_code}\n' --max-time 10 http://127.0.0.1:8082/health
```

## Related

- Skill notes: `bootstrap_local_environments`, `deploy_environment_feature`, `cut_next_release`, `production_db_export_gui`
- Spec: `ec2-production-commands.md` (full plain-language EC2 sequence)
- Local rule: `.cursor/rules/human-smoke-instructions.mdc`
