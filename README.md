# T3 Dev Workflow

A Codex plugin that packages reusable development workflow skills for TypeScript/Bun web-app repositories.

## Included skills

- `t3-code-todo` — implement a feature/fix through branch, domain routing, verification, and handoff.
- `t3-ship` — preflight, sensitive-change gate, push/merge, and deploy follow-up.
- `t3-pr-review` — multi-lens PR/diff review.
- `t3-security-review` — auth, secrets, provider routing, and sensitive-data review.
- `t3-dependency-audit` — package add/upgrade review.
- `t3-railway-verify` — Railway-oriented test/deploy verification handoff.
- `t3-cloudflare-ai-gateway` — Cloudflare AI Gateway and provider-routing workflow.

## Install as a Codex marketplace

From Codex, add this repository as a marketplace source:

```bash
codex plugin marketplace add brezzy1337/t3-dev-workflow
```

Then open `/plugins`, select the T3 Dev Workflow marketplace, and install `t3-dev-workflow`.

## Repository layout

```text
.agents/plugins/marketplace.json
plugins/t3-dev-workflow/
  .codex-plugin/plugin.json
  skills/
  references/
```

Project-specific instructions still belong in each repo's `AGENTS.md`, `CLAUDE.md`, package scripts, and deployment docs. This plugin provides generic workflow scaffolding; local project guidance remains authoritative.
