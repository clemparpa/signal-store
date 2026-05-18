# @fluch/signal-store

[![npm version](https://img.shields.io/npm/v/@fluch/signal-store.svg)](https://www.npmjs.com/package/@fluch/signal-store)
[![bundle size](https://img.shields.io/bundlephobia/minzip/@fluch/signal-store)](https://bundlephobia.com/package/@fluch/signal-store)
[![CI](https://github.com/clemparpa/signal-store/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/clemparpa/signal-store/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Node](https://img.shields.io/badge/node-%3E%3D22-brightgreen)](.nvmrc)
[![Docs](https://img.shields.io/badge/docs-starlight-blueviolet)](https://clemparpa.github.io/signal-store/)

> NgRx SignalStore-inspired state management for React, built on Preact signals.

`@fluch/signal-store` brings the ergonomic, composable store API of NgRx SignalStore to React. Stores are declarative pipelines of features (`withState`, `withComputed`, `withMethods`, `withHooks`), fully typed end-to-end, and reactive through `@preact/signals-core`. Async side-effects use RxJS via `rxMethod`, with two-way bridges (`toObservable` / `toSignal`).

## Quickstart

```bash
pnpm add @fluch/signal-store @preact/signals-core rxjs
```

```ts
import { signalStore, withState, withComputed, withMethods, patchState } from '@fluch/signal-store';

const Counter = signalStore(
  withState({ count: 0 }),
  withComputed((s) => ({ double: () => s.count * 2 })),
  withMethods((store) => ({
    inc: () => patchState(store, (s) => ({ count: s.count + 1 })),
  })),
);

const store = Counter();
store.inc();
console.log(store.count, store.double); // 1, 2
```

For React Provider/useStore bindings, see [the React guide](https://clemparpa.github.io/signal-store/guides/react/).

## Packages

| Package | Role |
| --- | --- |
| [`@fluch/signal-store`](packages/core) | Core: `signalStore`, features, `rxMethod`, bridges |
| [`@fluch/signal-store-entities`](packages/entities) | NgRx-style entity collection helpers |
| [`@fluch/signal-store-react`](packages/react) | React Provider/useStore bindings |
| [`@fluch/signal-store-devtools`](packages/devtools) | Redux DevTools Extension bridge |

Full API reference & guides → **[clemparpa.github.io/signal-store](https://clemparpa.github.io/signal-store/)**.

## Contributing

Issues and PRs welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for setup, workflow, and release policy. Use the templates under [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) when filing bugs or feature requests.

## Community

- Discussions → [GitHub Discussions](https://github.com/clemparpa/signal-store/discussions) for questions, ideas, show-and-tell
- Code of Conduct → [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) (Contributor Covenant 3.0)
- Security → [`SECURITY.md`](SECURITY.md) — report vulnerabilities privately via GitHub PVR
- Maintainer → [@clemparpa](https://github.com/clemparpa)

## License

[MIT](LICENSE) © 2026 Clement PARPAILLON
