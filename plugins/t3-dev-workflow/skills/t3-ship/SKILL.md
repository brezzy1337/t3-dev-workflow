---
name: t3-ship
description: Ship a prepared branch in a TypeScript/Bun web-app repo through preflight, sensitive-change review, GitHub push or PR, merge strategy, and Railway/deploy verification. Use when the user asks to ship, push, open a PR, merge to main, or trigger deployment.
---

# T3 Ship

Read `../../references/workflow-policy.md` first. If Railway is involved, also read `../../references/railway.md`.

## Workflow

1. Confirm current branch, clean status, target branch, and whether direct `main` push is allowed.
2. Run or request preflight checks from the repo overlay.
3. Inspect the diff. If sensitive domains changed, invoke/use `t3-security-review` and require explicit human approval before merge/deploy.
4. Push branch or merge to target only after gates pass.
5. If the deployment platform watches the target branch, confirm the pushed commit hash and ask for deploy logs if unavailable locally.
6. Summarize final branch, commit, verification, and deploy follow-up.

## Guardrails

- Do not force-push or rewrite history without explicit approval.
- Do not merge sensitive changes just because tests pass; human approval is a separate gate.
- Do not paste raw secrets or ask the user to paste raw secrets.
