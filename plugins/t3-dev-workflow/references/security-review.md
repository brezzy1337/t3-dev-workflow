# T3 Security Review Reference

Use for `t3-security-review` and for sensitive-change gates in other workflow skills.

## Blocking findings

Stop shipment until fixed or explicitly approved by a human if you find:

- Secret/API key logged, echoed, committed, persisted in plaintext, or sent to the client.
- Raw request/response/provider errors exposed where they can contain credentials or private payloads.
- User-owned keys routed through an unintended gateway/proxy or shared across users.
- Missing authn/authz on owner-only resources, admin actions, billing, deploy tokens, or persona/private data.
- SSRF or user-controlled baseURL/provider URL construction.
- SQL/command/path injection, unsafe deserialization, or arbitrary file access in reachable code.
- Migration or data change that can corrupt production data without a safe rollout plan.

## Review output format

Return:

```text
VERDICT: PASS | BLOCK | REVISE
Sensitive-change gate: required | not required
Findings:
- severity: file:line — issue — concrete fix
Verification reviewed:
- commands/logs inspected
Residual risks:
- concise notes
```

If any blocking finding exists, verdict is `BLOCK`. If no blocking issue exists but follow-up fixes are needed before merge, verdict is `REVISE`. Otherwise verdict is `PASS`.
