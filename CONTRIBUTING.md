# Contributing to @fluch/signal-store

Thanks for your interest in contributing. This repo is the monorepo for `@fluch/signal-store` and its companion packages — an NgRx SignalStore-inspired state management library for React built on Preact signals. See the [README](README.md) for the pitch and the [design spec](spec.md) for the architectural rationale behind every decision.

Issues, bug reports, feature requests and pull requests are all welcome.

## Prerequisites

- **Node.js** ≥ 22 (the [`.nvmrc`](.nvmrc) pin)
- **pnpm** 11 (the `packageManager` field in [`package.json`](package.json))
- **git**

## Setup

```bash
git clone https://github.com/clemparpa/signal-store.git
cd signal-store
pnpm install --frozen-lockfile
```

Repository layout:

```
packages/
  core/        → @fluch/signal-store           (signalStore, features, rxMethod, bridges)
  entities/    → @fluch/signal-store-entities  (NgRx-style entity collection helpers)
  react/       → @fluch/signal-store-react     (Provider + useStore bindings)
  devtools/    → @fluch/signal-store-devtools  (Redux DevTools Extension bridge)
apps/
  docs/        → Starlight documentation site
spec.md        → design source of truth
```

## Workflow

1. **Fork** the repo and clone your fork.
2. **Branch from `main`** using a descriptive prefix:
   - `feat/...` for new capabilities
   - `fix/...` for bug fixes
   - `docs/...` for documentation
   - `chore/...` for tooling, deps, CI
3. Make your changes and commit them (see [Commit messages](#commit-messages)).
4. Add a **changeset** if you touched a published package (see [Changesets — when to add one](#changesets--when-to-add-one)).
5. Run [`pnpm verify`](#local-validation) locally — it must be green.
6. Push and open a PR against `main`. The [PR template](.github/pull_request_template.md) prefills itself.

## Commit messages

We follow **[Conventional Commits 1.0](https://www.conventionalcommits.org/)**. Format:

```
<type>(<scope>): <description>
```

- **Types**: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`
- **Scopes** (in use in this repo): `core`, `entities`, `react`, `devtools`, `docs`, `deps`, `ci`, `release`, `spec`, `readme`, `community`
- **Description**: imperative, lowercase, no trailing period

Real examples from the history:

```
feat(core): add toSignal(observable, initial) with store-aware overload
docs(spec): add OSS maintainability stories to §11 roadmap
chore(deps): bump rxjs to 7.8.x
fix(ci): pin pnpm action to v6
docs(readme): polish root README and document GitHub Settings checklist
```

Merge commits for PRs are preserved as-is by GitHub (`Merge pull request #X from ...`) — no rewriting required.

## Local validation

A single command runs everything the CI runs:

```bash
pnpm verify
# equivalent to: pnpm build && pnpm lint && pnpm typecheck && pnpm test:run
```

This **must pass** before you push. It maps 1:1 to the `ci` job in [.github/workflows/ci.yml](.github/workflows/ci.yml).

Other useful scripts:

| Command | What it does |
| --- | --- |
| `pnpm test` | Vitest in watch mode |
| `pnpm test:run` | Vitest single run |
| `pnpm test:coverage` | Coverage report (v8) |
| `pnpm lint` | Biome check (no fixes) |
| `pnpm lint:fix` | Biome check + write fixes |
| `pnpm typecheck` | TypeScript `--noEmit` across all packages |
| `pnpm build` | Build all packages (tsup) |

**Git hooks** run automatically via husky:

- `pre-commit` → `lint-staged` formats staged `.ts`/`.json`/`.md`/`.yml` via Biome
- `pre-push` → `pnpm lint && pnpm typecheck && pnpm test:run`

Do **not** bypass these with `--no-verify`. If a hook fails, fix the underlying issue.

## Pull request checklist

- [ ] `pnpm verify` passes locally
- [ ] A changeset is added if a published package is touched
- [ ] Conventional commit format on every commit
- [ ] Docs updated (README / spec / Starlight) where relevant
- [ ] Linked issue (if any) referenced in the PR body

CI runs two jobs on every PR: `ci` (= `pnpm verify`) and `audit` (`pnpm audit --audit-level=high`, blocking). Both must pass before merge.

## Changesets — when to add one

A **changeset** is a small markdown file in `.changeset/` that records a user-facing change for a future release. Add one whenever your PR impacts a **published package** (`@fluch/signal-store`, `-entities`, `-react`, `-devtools`).

```bash
pnpm changeset
```

The CLI asks:

1. Which packages are affected.
2. The bump level for each (`patch` / `minor` / `major`).
3. A user-facing summary that will land in the package CHANGELOG.

**Skip the changeset for**: doc-only changes to repo-root files (README, this file, spec), CI / workflow / tooling changes, `apps/docs` changes — none of these ship to npm.

### Fixed mode reminder

The repo runs Changesets in [`fixed` mode](.changeset/config.json) across the four published packages. A `patch` changeset on any single package will bump **all four** to the same version at release time, even if the diff only touches one. This is by design — it keeps the consumer-side compatibility matrix flat (`^1.x.y` everywhere) at the cost of slightly noisy version bumps on untouched packages. Pick the **highest** bump level that's actually meaningful for any of the affected packages.

## Release process

The release flow is automated. Maintainers do not run `npm publish` manually.

### Semver policy

| Bump | Trigger |
| --- | --- |
| `major` | Breaking change to the public API. Rare. Announced ahead of time via [Discussions](https://github.com/clemparpa/signal-store/discussions). |
| `minor` | New capability or new non-breaking option. |
| `patch` | Bug fix, documentation update inside a package, internal refactor with no API impact. |

### Operator flow

1. A PR with a changeset merges to `main`.
2. The [`changesets/action`](https://github.com/changesets/action) bot opens (or updates) a PR titled **"Version Packages"** that bumps versions, regenerates per-package `CHANGELOG.md` files, and removes consumed changesets from `.changeset/`.
3. A maintainer reviews and merges the **Version Packages** PR.
4. [`.github/workflows/release.yml`](.github/workflows/release.yml) triggers on the resulting push to `main`, runs `pnpm release` (= `pnpm build && changeset publish`), publishes to npm with `access: public`, and creates per-package git tags + GitHub Releases.

There is **no root `CHANGELOG.md`** — per-package CHANGELOGs under `packages/*/CHANGELOG.md` are the source of truth.

## Reporting bugs and requesting features

Use the issue forms:

- [Bug report](.github/ISSUE_TEMPLATE/bug_report.yml)
- [Feature request](.github/ISSUE_TEMPLATE/feature_request.yml)

Blank issues are disabled. For questions, ideas, or show-and-tell, open a [GitHub Discussion](https://github.com/clemparpa/signal-store/discussions) instead.

**Security vulnerabilities**: do **not** open a public issue. See [`SECURITY.md`](SECURITY.md) for the private reporting flow.

## Design context

Significant design decisions — fully-typed feature pipeline, sync-only state in v1, `fixed` mode tradeoff, `rxMethod` semantics, `toObservable`/`toSignal` bridges, devtools sampling, etc. — are documented in [`spec.md`](spec.md) at the repo root. Read the relevant section before proposing architectural changes.

## Code of Conduct

This project follows the [Contributor Covenant](CODE_OF_CONDUCT.md). By participating you agree to abide by its terms.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
