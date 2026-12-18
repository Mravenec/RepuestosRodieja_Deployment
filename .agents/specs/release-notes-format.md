# `RELEASE.NOTES` format (Production repo)

## Intent

One ledger on Production `main` (`RELEASE.NOTES`) listing every land unit. Same idea as Guilford. Agents update it when cutting a train or shipping alone.

## Template

```text
[YYYY]
###########################################
**  release/{MM.DD} (MM DD YYYY)
- feature/{n}-{slug}
- feature/{m}-{slug}

**  ship-alone feature/{n}-{slug} (MM DD YYYY)
- feature/{n}-{slug}
```

## Rules

1. **Batch** lands use header `**  release/{MM.DD} (date)` then one bullet per included `feature/{}`.
2. **Ship-alone** lands use header `**  ship-alone feature/{n}-{slug} (date)` then a single matching bullet (do **not** use a bare `**  feature/…` header — that looked like a release train).
3. Newest entry at the **bottom** (append-only chronologically within the year block).
4. Never invent a `release/{MM.DD}` for a lone ship-alone unless the human asked.
5. Local `main` may not have this file; Production checkout is source of truth after land.

## Related

- `single-vs-batch-production-land.md`, `cut_next_release`, `deploy_environment_feature`
