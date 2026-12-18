# Spec: UAT smoke of `release/{MM.DD}` before Production

## Hard rule

After cutting **`release/{MM.DD}`** (batch from `next-release`), agents **must not**:

- merge / push Production `main`
- start EC2 sync / rebuild / restart

…until the human has **approved** the batch smoke on board column **`release-uat`**, against Local UAT (`4. UAT/repuestosRodieja_UAT`, branch `features/UAT` carrying the release tip; preserve UAT protected configs).

This is **not** an invisible agent-only gate: feature cards must sit in **`10. release-uat`** while that smoke runs. Canonical procedure: `.agents/specs/release-uat-smoke.md` + skill **`release_uat_smoke`**.

## Why

Per-feature `qa-uat` only proved each `feature/{}` alone. The release merges **two or more** features; interactions and conflict resolutions need one human pass on the **batch tip** before Prod.

**Ship-alone** features (human chose ship after a single feature’s `qa-uat`) **skip** `next-release` and **`release-uat`** — they already had human UAT for that feature alone.

## Order

```text
next-release (≥2) → human OK cut → release/{MM.DD} assembled + pushed
→ sync release product tip onto features/UAT (keep UAT props)
→ move all batch feature cards → release-uat
→ human guided UAT smoke (one action / message; per-feature script, deduped)
→ pre-land GUI backup → Production main → EC2 → Prod smoke
→ ONLY THEN Local main
```

## Related

- Skill: `cut_next_release`, `release_uat_smoke`
- Specs: `release-uat-smoke.md`, `single-vs-batch-production-land.md`, `production-smoke-before-local-main.md`, `human-smoke-instructions.md`
- Local rule: `next-release.mdc`, `release-uat-smoke.mdc`
