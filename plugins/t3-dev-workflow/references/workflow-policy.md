# T3 Dev Workflow — shared policy

Use this reference for any `t3-*` workflow skill.

## Project overlay first

Before applying this generic workflow, inspect local project guidance if present:

1. `AGENTS.md`
2. `CLAUDE.md`
3. `.agents/**`
4. `README.md`, package scripts, CI config, deploy docs

Local project guidance wins over this generic policy for exact commands, domains, sensitive globs, branch naming, and deployment targets.

## Default domains

Classify work so implementation, review, and verification are scoped:

- **frontend** — web UI, components, client API wrappers, styles, accessibility.
- **api-surface** — HTTP routes, request/response schemas, API contracts.
- **data-layer** — database schema, migrations, persistence adapters, ledgers.
- **provider-routing** — AI/model provider adapters, gateway/baseURL routing, model-tier maps.
- **auth-and-secrets** — auth, sessions, key intake/storage, server-held credentials, token minting.
- **infra-deploy** — Railway, Cloudflare, env vars, CI, queues, workers.
- **tests-docs** — tests, docs, examples, config reference.

Treat `auth-and-secrets` and provider credential handling as sensitive unless the project overlay says otherwise.

## Default verification ladder

Prefer the repo's own scripts. If no overlay exists, try in this order:

1. Typecheck/lint for the changed package.
2. Targeted tests for changed behavior.
3. Full test suite.
4. Build.
5. Deploy verification if the change affects runtime config or deployment.

For Bun monorepos, common commands are:

```bash
bun test
bun run lint
bun run build
```

When local tooling is unavailable, produce exact commands for the user's CI/Railway/remote agent.

## Git discipline

- Work on a feature branch unless the user explicitly allows direct `main` pushes.
- Keep commits focused and messages conventional.
- Do not force-push, reset, delete branches, or rewrite history without explicit user approval.
- Before pushing, run available verification or clearly state what could not be run.

## Sensitive-change gate

If the diff touches sensitive domains or globs, pause before merge/deploy and require explicit human approval after summarizing the security-relevant diff and verification.
