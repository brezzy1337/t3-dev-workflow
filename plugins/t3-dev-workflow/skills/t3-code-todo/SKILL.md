---
name: t3-code-todo
description: Implement a change request in a TypeScript/Bun web-app repo using domain routing, feature branches, targeted edits, verification, sensitive-change gates, and a clean handoff to shipping. Use when the user asks to code a todo, implement a feature, fix a bug, or prepare a branch for shipment.
---

# T3 Code Todo

Read `../../references/workflow-policy.md` first.

## Workflow

1. Read the request and inspect local project overlay files (`AGENTS.md`, `CLAUDE.md`, scripts, CI, deploy docs).
2. Classify touched domains and sensitive areas.
3. Create or confirm a feature branch unless the user explicitly requested direct `main` work.
4. Implement the smallest coherent change. Keep domain boundaries clean.
5. Update tests/docs/config references alongside behavior.
6. Run targeted verification, then broader checks when practical.
7. If sensitive domains changed, summarize the diff and require explicit human approval before merge/deploy.
8. Hand off to `t3-ship` or provide exact push/PR/deploy commands.

## Output

Report changed files, verification run, any blocked checks, and the recommended next command.
