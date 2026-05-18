# Security Policy

## Reporting a vulnerability

**Do not open a public GitHub issue for security reports.**

Report vulnerabilities privately through **[GitHub Private Vulnerability Reporting](https://github.com/clemparpa/signal-store/security/advisories/new)**. This creates a confidential advisory visible only to the maintainer and the reporter.

Please include:

- A description of the vulnerability and its impact
- A minimal reproduction (code snippet, repro repo, or steps)
- Affected package(s) and version(s)
- Your suggested fix or mitigation, if any

## Supported versions

Only the **`HEAD` of `main`** is supported. The project follows a single moving-target branch model — there are no LTS branches and no backports to older minor/patch versions.

| Version | Supported |
| --- | --- |
| `HEAD` of `main` (= latest published) | ✅ |
| Any prior version | ❌ |

If a vulnerability is confirmed, the fix lands on `main` and ships in the next published release across all four packages (see the `fixed` Changesets mode documented in [`CONTRIBUTING.md`](CONTRIBUTING.md#release-process)).

## Response SLA

- **Acknowledgement** within **7 days** of the report being filed
- **Triage and severity assessment** within 14 days
- **Patch + GitHub Security Advisory (GHSA)** released according to CVSS severity:
  - Critical / High → as fast as practical, typically within 14 days
  - Moderate / Low → bundled into the next regular release

## Scope

### In scope

The four published packages:

- `@fluch/signal-store` ([`packages/core`](packages/core))
- `@fluch/signal-store-entities` ([`packages/entities`](packages/entities))
- `@fluch/signal-store-react` ([`packages/react`](packages/react))
- `@fluch/signal-store-devtools` ([`packages/devtools`](packages/devtools))

### Out of scope

- **Upstream dependency vulnerabilities** (`@preact/signals-core`, `rxjs`, `react`, etc.). Those belong to the upstream maintainers. This repo runs [Dependabot](.github/dependabot.yml) and [`pnpm audit` in CI](.github/workflows/ci.yml) (blocking on high+critical) to pull upstream fixes promptly.
- **Documentation site internals** ([`apps/docs`](apps/docs)) — not a published artifact.
- **Build tooling, CI, or local-developer-only scripts.**

## Disclosure policy

We follow **coordinated disclosure**. The reporter is credited in the published GitHub Security Advisory by default — let us know in your report if you prefer to remain anonymous.

Public disclosure happens together with the patch release, not before.
