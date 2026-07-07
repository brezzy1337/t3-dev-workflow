---
name: t3-dependency-audit
description: Audit dependency additions or upgrades in a TypeScript/Bun project for canonical package identity, slopsquatting risk, install-script risk, lockfile changes, version pinning, and minimum-age/cooldown policy. Use before adding or bumping npm/Bun packages.
---

# T3 Dependency Audit

Read `../../references/workflow-policy.md` first.

## Workflow

1. Confirm whether the dependency is necessary or if existing packages can satisfy the need.
2. Verify the package name, source, maintainer, repository, downloads/adoption, and release recency using authoritative package metadata when network access is available.
3. Respect repo package-manager policy (`bunfig.toml`, lockfile, frozen install, ignored scripts, minimum release age).
4. Prefer exact pins and commit the lockfile.
5. If network/install is unavailable, ask for the exact CI/Railway install output rather than guessing.

## Output

Return `APPROVE`, `REJECT`, or `NEEDS HUMAN`, with package, version, evidence, risks, and required commands.
