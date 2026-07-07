# Railway verification handoff

Use when the repo deploys or tests through Railway, or when local Bun/DB/provider access is unavailable.

## Ask for outputs, not secrets

Never ask the user to paste Railway tokens, service secrets, API keys, or full env dumps. Ask them to run commands through their Railway agent and paste sanitized logs.

## Useful command sets

Targeted verification:

```bash
bun test <targeted-test-files>
cd apps/api && bun run lint
```

Broad verification:

```bash
bun test
bun run lint
bun run build
```

Deploy verification:

```bash
railway status
railway logs --service <service> --deployment
```

Adapt commands to the repo's package manager and scripts.

## Interpreting failures

- Separate code failures from missing env/DB/provider secrets.
- For migration failures, identify whether deploy ran migrations and whether enum/type changes are safe for existing rows.
- For provider-routing changes, verify boot logs show the expected gateway/model route without printing secrets.
