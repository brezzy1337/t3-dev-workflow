---
name: t3-pr-review
description: Review a pull request or local diff in a TypeScript/Bun web-app repo across correctness, architecture, security, consistency, redundancy, tests, and deployment risk. Use when the user asks to review a PR, inspect a diff, adjudicate readiness, or run a multi-lens code review before shipping.
---

# T3 PR Review

Read `../../references/workflow-policy.md` first. For sensitive changes, also read `../../references/security-review.md`.

## Workflow

1. Identify the diff range or PR branch. If unclear, compare current branch to `main`.
2. Classify changed domains and sensitive areas from local overlay guidance.
3. Review with these lenses:
   - **Correctness** — does behavior match the request and edge cases?
   - **Architecture** — does the change preserve boundaries and abstractions?
   - **Security** — auth, secrets, provider routing, user data, injection, SSRF.
   - **Consistency** — naming, error shape, UI copy, docs/env examples, tests.
   - **Redundancy** — duplicated logic, dead code, unnecessary dependency/package changes.
   - **Operations** — migrations, deploy config, boot logs, Railway/Cloudflare/env impact.
4. Mark findings as `BLOCKING`, `high`, `medium`, or `low`.
5. Give a final verdict: `PASS`, `REVISE`, or `BLOCK`.

## Output

Use this shape:

```text
VERDICT: PASS | REVISE | BLOCK
Sensitive-change gate: required | not required
Summary:
- ...
Findings:
- severity: file:line — issue — concrete fix
Verification recommended:
- ...
```
