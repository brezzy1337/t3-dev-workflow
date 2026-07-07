---
name: t3-railway-verify
description: Coordinate Railway-based verification for a TypeScript/Bun app when local tests, builds, deploy logs, migrations, or runtime smoke checks need to run on Railway. Use when the user mentions Railway testing, Railway deploys, Railway logs, or asks what to send to a Railway agent.
---

# T3 Railway Verify

Read `../../references/railway.md` and `../../references/workflow-policy.md` first.

## Workflow

1. Identify what changed and choose targeted commands first.
2. Give the user/Railway agent exact commands to run.
3. Ask for sanitized output only; never request raw env or secrets.
4. Classify failures as code, environment, migration, dependency install, provider config, or deploy platform.
5. Recommend the next minimal fix or next broader verification command.

## Output

Provide a copy-paste command block and a concise checklist of logs/results needed.
