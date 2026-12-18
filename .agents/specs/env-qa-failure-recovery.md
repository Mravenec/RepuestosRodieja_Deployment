# Env QA failure recovery (Dev / Stage / UAT)

## Intent

If a **`feature/{n}-{slug}`** fails QA on an environment line, that broken merge must **not** stay in `features/{development,stage,UAT}` or ride into **`next-release` / Production**. Fix the feature branch, then re-merge the repaired unit.

## Correct (yes) — full pipeline again

1. **Stop advancement** — do not move the feature card forward; do not cut a release that includes the broken tip.
2. **Remove the bad merge from every env line that already absorbed it** (UAT and, if present, Stage and Dev):
   - Prefer `git revert` of the merge commit(s) that introduced the feature on `features/{env}`, **or** reset that env branch to the last known-good SHA (with human OK if shared).
   - Keep **protected files** for that env. Never delete the immortal `features/{development,stage,UAT}` branch itself.
3. **Repair on Local** on **`feature/{n}-{slug}`** (tickets / `_epic` as needed) — not by hacking only the env worktree.
4. **Board rewind on the feature card** as needed so work is honest: back toward **`doing` / `testing` / `smoke-local`** (human) → **`local-ready`** again. Do **not** jump from a Local hotfix straight into `qa-uat` or `next-release`.
5. **Full hop again (never skip):**
   - Human **`smoke-local`** of the repaired feature on Local `_epic` → **`local-ready`**
   - **`qa-development`** (merge + agent smoke)
   - **`qa-stage`** (merge + agent smoke)
   - **`qa-uat`** (merge + human smoke)
6. Only then:
   - **Single feature:** card → **`production`** → both mains.
   - **Batch:** card may sit in **`next-release`** with the **repaired** tip so `release/{MM.DD}` gets the fixed branch, not the broken one.

## Environment-only defect

Some failures cannot appear on Local. Example: Export stays disabled on Development because that schema is `repuestos_rodieja_development`, while Local's schema is `repuestos_rodieja` and the same button already worked there.

1. Still repair on Local **`feature/{n}-{slug}`** (the worktree). Do not edit Local `main`. Do not leave the fix only on `features/{development,stage,UAT}`.
2. Put that same product tip back on the environment that failed. Protected files stay the destination's.
3. The human re-checks **that** environment. Do not rewind the card to `smoke-local` when Local cannot show the bug.
4. Later hops still run in order. Do not skip Stage or UAT because Development was re-checked.

When the same screen fails on Local too, use the full rewind above (remove the bad merge, human `smoke-local`, then every hop again).

## Wrong (no)

- Leave the broken merge on `features/UAT` and “fix forward” only on Local without cleaning the env line.
- Hotfix only on `features/UAT` and never back-port to `feature/{n}-{slug}` (Local/`next-release` would diverge).
- Skip Dev/Stage after a Local fix (“solo re-smoke UAT”).
- Cut `release/{MM.DD}` or land Production while UAT still fails.
- Drop other good features from the env line just to clear one bad one (revert/isolate that feature’s commits instead).

## Single `feature/{}` vs batch

| Path | After repair |
|------|----------------|
| Lone feature | Re-promote → UAT OK → land `feature/{}` (no `next-release`) |
| Several features | Re-promote the fixed one; queue **`next-release`** only with good tips → cut release |

## Related

- Skill: `deploy_environment_feature`
- Specs: `promote-unified-feature.md`, `single-vs-batch-production-land.md`
- Rule: Local `.cursor/rules/promote-unified-feature.mdc`
