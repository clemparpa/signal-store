# @fluch/signal-store

NgRx SignalStore-inspired state management for React, built on [@preact/signals-core](https://www.npmjs.com/package/@preact/signals-core). Stores are declarative pipelines of features (`withState`, `withComputed`, `withMethods`, `withHooks`), fully typed end-to-end. Async side-effects use RxJS via `rxMethod`, with two-way bridges between signals and observables.

This is the **core** package. For React Provider/`useStore` bindings, see [`@fluch/signal-store-react`](../react). For NgRx-style entity collection helpers, see [`@fluch/signal-store-entities`](../entities). For Redux DevTools integration, see [`@fluch/signal-store-devtools`](../devtools).

## Install

```sh
pnpm add @fluch/signal-store @preact/signals-core rxjs
```

`@preact/signals-core` and `rxjs` are peer dependencies. If you use the library inside React JSX, also install [`@preact/signals-react`](https://www.npmjs.com/package/@preact/signals-react) for fine-grained reactivity in components.

## Quick start

```ts
import {
  signalStore,
  withState,
  withComputed,
  withMethods,
  patchState,
} from '@fluch/signal-store';
import { computed } from '@preact/signals-core';

const Counter = signalStore(
  withState({ count: 0 }),
  withComputed(({ count }) => ({
    double: computed(() => count.value * 2),
  })),
  withMethods((store) => ({
    inc: () => patchState(store, (s) => ({ count: s.count + 1 })),
  })),
);

const store = Counter();
store.inc();
store.count.value;  // → 1
store.double.value; // → 2
```

`signalStore(...features)` returns a **factory**. Calling it builds an instance whose shape is the union of every feature's contribution, fully inferred.

## Features

Features run left-to-right. Later features see everything the earlier ones produced.

### `withState(initial)`

Declares the reactive state slice. Each top-level key becomes a `Signal<T>`.

```ts
withState({ count: 0, todos: [] as string[] });
// store.count: Signal<number>
// store.todos: Signal<string[]>
```

State is **flat** by design — nested objects are stored as a single signal and replaced atomically by `patchState`.

### `withComputed(fn)`

Adds derived signals built from upstream state and computed.

```ts
withComputed(({ count }) => ({
  double: computed(() => count.value * 2),
  isEven: computed(() => count.value % 2 === 0),
}));
```

The function receives the store as built so far; return a record of `ReadonlySignal`s.

### `withMethods(fn)`

Adds plain methods. Use `patchState` inside to mutate state.

```ts
withMethods((store) => ({
  inc: () => patchState(store, (s) => ({ count: s.count + 1 })),
  setTodos: (todos: string[]) => patchState(store, { todos }),
}));
```

`patchState(store, partial)` accepts either a partial object or an updater `(state) => partial`. Only the keys you provide are touched; unrelated signals don't notify.

### `withHooks({ onInit, onDestroy })`

Lifecycle hooks. `onInit` runs at construction, `onDestroy` runs at `destroyStore` (or at React unmount when the store is scoped to a Provider).

```ts
withHooks({
  onInit: (store) => {
    console.log('store ready');
  },
  onDestroy: (store) => {
    console.log('store gone');
  },
});
```

## RxJS bridges

### `rxMethod(operator)`

Define an async method as an RxJS pipeline. The returned function takes either a value or a `Signal<T>` / `Observable<T>` and pipes it through.

```ts
import { rxMethod } from '@fluch/signal-store';
import { switchMap, tap } from 'rxjs';

const Users = signalStore(
  withState({ user: null as User | null }),
  withMethods((store) => ({
    loadUser: rxMethod<string>((id$) =>
      id$.pipe(
        switchMap((id) => fetchUser(id)),
        tap((user) => patchState(store, { user })),
      ),
    ),
  })),
);

Users().loadUser('alice');
```

Subscriptions are tracked on the store and cleaned up by `destroyStore` (or by the React Provider at unmount).

### `toObservable(signal)`

Lift a signal into an Observable. Emits the current value synchronously on subscribe, then on every change.

```ts
import { toObservable } from '@fluch/signal-store';

toObservable(store.count).subscribe(console.log);
```

### `toSignal(observable, initial)`

Materialize an Observable into a `ReadonlySignal`. Two signatures:

```ts
// Standalone — caller manages teardown
const [count, dispose] = toSignal(stream$, 0);

// Store-aware — auto-cleanup via store lifecycle
const count = toSignal(store, stream$, 0);
```

## Manual lifecycle: `destroyStore`

If you build a store outside a React Provider (singleton module pattern, tests, scripts), call `destroyStore(instance)` when you're done to tear down `rxMethod` subscriptions and `onDestroy` hooks. Inside [`@fluch/signal-store-react`](../react), this is automatic.

## React usage

Use the [`@fluch/signal-store-react`](../react) package to scope a store to a component subtree:

```tsx
import { createStoreContext } from '@fluch/signal-store-react';

const { Provider, useStore } = createStoreContext(() => Counter());

function Display() {
  const store = useStore();
  return <span>{store.count.value}</span>;
}
```

You can also use the core directly as a module-level singleton — fine for app-wide state that doesn't need per-instance scoping.

## Docs

Full guide and API reference: <https://clemparpa.github.io/signal-store/>.
