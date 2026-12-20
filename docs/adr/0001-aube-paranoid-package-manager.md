---
status: accepted
---

# aube with paranoid mode for package management

Countdown is a small Vite microsite with a non-trivial npm tree for build, test, Lighthouse and Playwright image generation, published to GitHub Pages. Supply-chain risk on registry packages and install-time lifecycle scripts matters for any project that runs headless browsers in CI. We moved from pnpm to [aube](https://aube.jdx.dev/) with strict install-time protections, matching the fleet pattern (progression, ambassy).

## Decision

1. **aube as the sole package manager** — native `aube-lock.yaml` (imported from the former `pnpm-lock.yaml`). Atomic cutover across local development, CI and documentation.
2. **`paranoid: true`** in `aube-workspace.yaml` — jailed builds, strict store integrity, and a seven-day minimum release age (aligned with Renovate; see ADR 0002).
3. **Explicit build approval** — lifecycle scripts run only when listed in `allowBuilds`, which is currently empty.
4. **CVE audit in CI** — `aube audit --audit-level moderate --ignore-unfixable` in the `lint-test` job and in `./script/cibuild`.
5. **Version pinning** — `aube` and `node` in `.tool-versions`, `packageManager: "aube@2.11.3"` in `package.json`, and `packageManagerStrictVersion: true`.
6. **CI bootstrap via mise** — `jdx/mise-action` installs Node and aube from `.tool-versions`; the aube store is cached on `aube-lock.yaml`; frozen installs go through `aube ci` (`./script/ci-install`).
7. **Local tasks** — `mise run bootstrap`, `update`, `update-deps` and `cibuild` for the usual contributor flows.
8. **Trust-policy exception** — `chromium-bidi` (a dependency of Lighthouse and Puppeteer) is on `trustPolicyExclude` by bare name. It publishes with registry signatures only, which aube does not count as trust evidence, and its Chrome-style prerelease versions cannot be matched by a durable range.

## Considered options

**Keep pnpm with Renovate only (rejected)** — the fleet standard is aube plus Renovate, and pnpm does not share the paranoid install story.

**Phased cutover (rejected)** — mixed package managers defeat the paranoid guarantees until the cutover completes.

**aube without paranoid mode (rejected)** — weaker protection against freshly published malicious packages and unreviewed lifecycle scripts.

## Consequences

- Contributors need [mise](https://mise.jdx.dev/) and run `aube install` or `aube ci`.
- New dependencies with lifecycle scripts need an explicit `allowBuilds` entry before CI passes.
