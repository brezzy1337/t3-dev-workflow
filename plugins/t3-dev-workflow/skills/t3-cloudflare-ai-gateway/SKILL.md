---
name: t3-cloudflare-ai-gateway
description: Design, implement, or review Cloudflare AI Gateway and model-provider routing in TypeScript/Bun apps, including Anthropic gateway routes, OpenAI-compatible /compat routes, dynamic routing, custom providers, BYO-key separation, env vars, and sanitized provider errors. Use when working on Cloudflare AI Gateway, Sakana/Fugu, Anthropic, model tiers, provider base URLs, or gateway deployment config.
---

# T3 Cloudflare AI Gateway

Read `../../references/workflow-policy.md` and `../../references/security-review.md` first.

## Routing principles

- Keep provider API shapes explicit: Anthropic-compatible routes are not OpenAI-compatible routes.
- Treat model-tier strings and provider routes as separate concepts.
- Build gateway/base URLs only from operator-controlled env vars, never user input.
- Keep BYO user keys on the intended direct/provider path; do not route them through observability gateways unless the user explicitly consented and the product policy allows it.
- Keep server-held provider keys server-side; never expose them to client code, logs, persisted job payloads, or error responses.
- For custom providers/dynamic routes, document the required dashboard-side route names and upstream model IDs.

## Implementation checklist

1. Add env vars with safe defaults and `.env.example`/docs updates.
2. Add route selection helpers with unit tests for configured/unconfigured states.
3. Gate unsupported provider/tier combinations early with sanitized errors.
4. Test that legacy overrides do not accidentally affect unrelated providers.
5. Add route-level tests for account/BYO/anon behavior where provider access differs.
6. Add boot-log wording that confirms route IDs without printing secrets.
7. For deploy, provide Railway/Cloudflare smoke checks.

## Review checklist

- No user-controlled SSRF through baseURL/model/provider route construction.
- No raw provider error body returned to the client.
- No raw request body/header logs that could contain credentials or prompts.
- BYO and managed-key paths are separated and tested.
- Fallback/dynamic routing semantics are documented outside code when dashboard config is required.
