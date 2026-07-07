---
name: t3-security-review
description: Review a code diff for security issues in TypeScript/Bun web apps, especially auth, sessions, API-key handling, provider gateways, server-held credentials, billing, deploy tokens, and sensitive data exposure. Use before merging sensitive changes or when the user asks for a security review.
---

# T3 Security Review

Read `../../references/security-review.md` and `../../references/workflow-policy.md` first.

## Workflow

1. Identify changed files and sensitive domains from local overlay guidance.
2. Inspect the diff, not just filenames.
3. Check credential lifecycle: input, validation, storage, use, logging, errors, client exposure, and deletion/expiry.
4. Check authz boundaries: owner-only data, admin/tester paths, billing, deploy tokens, public/private resources.
5. Check provider routing: fixed base URLs, no user-controlled SSRF, BYO keys do not transit unintended gateways, server-held keys stay server-side.
6. Return the required verdict format from `security-review.md`.

Be conservative: when in doubt on credential exposure, mark the gate required and explain the risk concretely.
