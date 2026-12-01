---
description: "Testing and maintaining the rotki frontend: unit and component tests with Vitest, end-to-end tests with Playwright, linting, and Vue/TypeScript conventions."
---

# Vue/TypeScript

This page describes the rotki app's frontend, the pnpm workspace in the `frontend` directory of the rotki
repository. The short form of these rules, together with the commands to run before a change is done, is
in [`AGENTS.md`](https://github.com/rotki/rotki/blob/develop/AGENTS.md) at the repository root. That file
is kept current with the code, so if the two disagree, follow `AGENTS.md`.

For environment variables, the development proxy, multiple dev instances and the workspace layout, see
[Working with the Frontend](/contribution-guides/working-with-frontend).

## Repositories

The frontend work is spread over a few repositories. They share the core Vue and TypeScript style: explicit
imports, explicit types, `get()`/`set()` instead of `.value`, and type-based macros. The rest of this page
is specific to the rotki app. Each repository has its own `CONTRIBUTING.md` (setup, layout, commits) and
`AGENTS.md` (rules and checks), and for code in that repository they win over this page: the UI library,
for example, selects test elements by `data-id` and exports its components from an index file. The UI
library also has a `MAINTAINING.md` for releases and dependency updates.

| Repository                                                    | What it is                                                                        | Pull requests target      |
| ------------------------------------------------------------- | --------------------------------------------------------------------------------- | ------------------------- |
| [rotki/rotki](https://github.com/rotki/rotki)                 | The application. The frontend is the pnpm workspace in `frontend/`                | `develop` (or `bugfixes`) |
| [rotki/ui-library](https://github.com/rotki/ui-library)       | `@rotki/ui-library`: the `Rui*` components, composables, icons and Tailwind theme | `main`                    |
| [rotki/eslint-config](https://github.com/rotki/eslint-config) | `@rotki/eslint-config`: the shared ESLint flat config                             | `main`                    |
| [rotki/eslint-plugin](https://github.com/rotki/eslint-plugin) | `@rotki/eslint-plugin`: rotki-specific lint rules, used by rotki and the config   | `main`                    |
| [rotki/rotki.com](https://github.com/rotki/rotki.com)         | The rotki.com website (Nuxt) and the premium checkout                             | `main`                    |

rotki and rotki.com consume the three packages from npm, and the packages consume each other:
`@rotki/eslint-config` takes `@rotki/eslint-plugin` as an optional peer dependency, so a project that uses
the plugin's rules installs both, and the UI library lints itself with both. A change to a package reaches
the apps only after it is released and the apps bump their version (see [Common Flows](#common-flows)).

What the repositories share:

- **Node and pnpm**: Node 24 from each repository's `.nvmrc`, and the pnpm version pinned in
  `packageManager` in the workspace's `package.json` (`frontend/package.json` in rotki). Use pnpm for
  everything (`pnpm dlx` instead of `npx`).
- **Exact versions and a release cooldown**: dependencies are pinned exactly (`saveExact`), and pnpm
  refuses packages younger than 7 days (`minimumReleaseAge`), except a short list that includes rotki's own
  packages. See [Dependencies](#dependencies).
- **Git hooks**: a pre-commit hook lints the staged files. Do not skip it with `--no-verify`.
- **Commits**: the package repositories and rotki.com use
  [Conventional Commits](https://www.conventionalcommits.org/), checked by commitlint. Their release notes
  are generated from the `feat` and `fix` subjects, so write the subject for the consumer. rotki itself
  keeps commit titles at most 50 characters long and describes the change in the body; see its
  `AGENTS.md`.
- **Agent commits**: a commit made by a coding agent ends with the `LLM-Model:` and `Harness:` trailers
  described in each repository's `AGENTS.md`, and has no AI `Co-Authored-By` trailer.

## Commands

Run every frontend command from `frontend/`, not from the repository root or `frontend/app/`. Use the
workspace scripts instead of calling `eslint`, `vitest` or `vue-tsc` directly: some lint rules resolve paths
relative to the workspace.

| Task                                     | Command                                                         |
| ---------------------------------------- | --------------------------------------------------------------- |
| Install                                  | `pnpm install --frozen-lockfile`                                |
| Start the app (Electron / browser)       | `pnpm dev` / `pnpm dev:web`                                     |
| Check files without changing them        | `pnpm run lint:file:check <paths>`                              |
| Fix specific files                       | `pnpm run lint:file <paths>`                                    |
| Run one spec or a directory              | `pnpm run test:unit <path>`                                     |
| Run the full unit suite                  | `pnpm run test:unit`                                            |
| Lint everything                          | `pnpm run lint` (`lint:all` also checks styles and i18n)        |
| Build / typecheck                        | `pnpm run build` / `pnpm run typecheck`                         |
| Lint, build and unit tests in one go     | `pnpm run check`                                                |
| Find unused files, exports, dependencies | `pnpm run knip`                                                 |
| Check dev-proxy changes                  | `pnpm run test:proxy` (the app typecheck does not cover it)     |
| Run the end-to-end tests                 | `pnpm run test:e2e:shards` or `pnpm run test:e2e`               |
| Recover a broken install or build        | `pnpm run clean:modules`, then `pnpm install --frozen-lockfile` |

Pass arguments to pnpm scripts without a `--` separator: `pnpm run test:unit src/modules/balances`. The
one exception is forwarding Playwright flags through the sharded e2e runner (see
[End-to-End Tests](#end-to-end-tests)).

If a typecheck dies with "JavaScript heap out of memory" in a container or other memory-limited
environment, the limit is usually the cause, not the code: Node sizes its heap from it, and the typecheck
needs more than 2 GB.

## Testing

The frontend has two kinds of tests: unit and component tests with Vitest and Vue Test Utils, and
end-to-end tests with Playwright.

### Unit Tests

Unit tests cover functions, composables, stores and components in isolation:

```sh
pnpm run test:unit                          # full suite, with coverage
pnpm run test:unit src/modules/balances     # a directory or a single spec
pnpm run test:unit:watch                    # watch mode
```

Vitest does not typecheck. After changing a `.spec.ts`, run the full
`pnpm run typecheck` as well.

**File naming and location**: a `.spec.ts` file takes the name of the file it tests and sits next to it.

```
src/modules/balances/use-balances-store.ts
src/modules/balances/use-balances-store.spec.ts

src/modules/accounts/import-export/use-account-import.ts
src/modules/accounts/import-export/use-account-import.spec.ts
```

Shared fixtures, mocks and setup live in `frontend/app/tests/unit/` and are imported through `@test/*`.

### Component Tests

Components with behavior need tests. Move complex logic out of the SFC into a composable and test that
directly, then test the component's public wiring:

- what it renders for given props,
- the events it emits and their payloads,
- the calls it makes to its dependencies,
- its enabled and disabled states.

Avoid reaching into `wrapper.vm`, asserting on a child's class list, or writing tests that only mount the
component. A pure display wrapper needs no test of its own. Put the contract in the titles:
`it('should emit the selected account when a row is clicked')`.

Select elements by a scoped, kebab-case `data-testid` (for example `service-key-api-key`), not by DOM paths
or class names. `@rotki/ui-library` components have no test id prop, but a `data-testid` on a `Rui*`
component falls through `$attrs` onto its root element.

The shared setup unmounts `mount` and `shallowMount` wrappers; clean up manual `createApp` mounts yourself.
To test the content of a teleported overlay (a menu, dialog or tooltip), stub it with a slot pass-through.

### Mocks

- Type mocks from the real dependency: `ReturnType<typeof useX>`, or `vi.fn<(id: number) => void>()`.
- Use `createMock<T>()` from `@test/utils/create-mock` for large or branded types. Its proxy returns truthy
  stubs for any property you leave out, so set every boolean the code reads.
- `useI18n()` is already mocked with the `@test/i18n` echo translator.
- When a `vi.mock` factory needs runtime imports, use `await import()` inside an async `vi.hoisted`
  callback, never `require`:

```typescript
const { count } = await vi.hoisted(async () => {
  const { ref } = await import('vue');
  return { count: ref<number>(0) };
});
```

- Narrow values with Vitest's `assert()` before your expectations. Do not put expectations behind an `if`
  that can skip them silently.
- Pass real objects as props, not a `createMock()` proxy: Vue rejects it as a function.
- For an error path, assert the content of the message the user sees, not only that a notify call
  happened.

### A Passing Spec Prints Nothing

A `[Vue warn]`, an MSW warning or a stack trace in the output of a passing run means the test setup is
wrong, so the spec is not testing what it claims. Fix it in the change that introduces it, or when you touch
that spec. For an expected `console.error`, use `captureConsoleError()` from
`@test/utils/capture-console-error` and assert on the spy; never silence output without asserting.

| Output                                                                    | Cause and fix                                                                                                     |
| ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `onBeforeMount is called when there is no active component instance`      | A composable ran outside a component. Wrap it with `withSetup()` from `@test/utils/with-setup`.                   |
| `Extraneous non-props attributes ... fragment or text or teleport root`   | A local stub with a fragment root. Use the shared stub from `@test/stubs/` or set `inheritAttrs: false`.          |
| `[MSW] ... without a matching request handler`                            | The code makes a request the spec did not plan for. Add a handler with `server.use()` or mock the API composable. |
| `Invalid prop: ... Expected Object, got Function`                         | A `createMock()` proxy passed as a prop. Pass a real object.                                                      |
| `Invalid prop: ... got Undefined`                                         | A required prop is missing. Pass it, or fix the component if the app can render without it.                       |
| A `TypeError` from app code in a passing test                             | A mock returns the wrong shape and the code swallows the failure. Give it the real response shape.                |
| `Avoid app logic that relies on enumerating keys on a component instance` | A matcher got `wrapper.vm`. Compare an element or a value instead.                                                |

```typescript
const table = useTable(); // ❌ its hooks never run
const { result: table } = withSetup(() => useTable()); // ✅
```

### Check That a Test Can Fail

For a new or changed behavior test, temporarily revert the fix (or invert its guard), confirm that the
intended tests fail and only those, then restore the code and run them again. Break the specific line, not
the whole feature. A test that still passes against the broken code cannot catch the bug and needs a
different assertion.

Be wary of "not called" and "nothing emitted" assertions: an exception thrown in the middle of a handler
satisfies them too.

### End-to-End Tests

The end-to-end (`e2e`) suite uses [Playwright](https://playwright.dev/) and runs against the real Python
backend, so it needs the Python environment with all dependencies installed. The tests replay real user
flows through the application.

```sh
pnpm run test:e2e:shards              # isolated stacks, four shards by default
pnpm run test:e2e:shards -n 2 <spec>  # a subset on two shards
pnpm run test:e2e:shards -- --grep <pattern>  # forward Playwright flags after --
pnpm run test:e2e                     # one worker against one backend
```

The backend is single-user, so the unsharded run uses one Playwright worker. The sharded runner starts an
isolated backend per shard; logs end up in `frontend/app/.e2e/shard-N/logs/shard.log` and the merged report
in `frontend/app/playwright-report`.

To pick tests and step through their traces in the Playwright UI:

```sh
pnpm run --filter rotki test:e2e:ui
```

Playwright specs, page objects and helpers live in `frontend/app/tests/e2e/`. Locate table rows by their
fixture content, not by index: tables are virtualized, so the number of rows in the DOM is not the number
of rows in the data.

### Checking a Change in the Running App

Unit tests and lint do not prove a UI change. Check its behavior, layout and failure paths in the app.

- Start an isolated instance with `pnpm run dev:web --instance <name> --no-seed` and read the ports from
  its log. Without `--instance` it uses the shared default data directory, which can hold real profiles.
  Remove it afterwards with `pnpm run dev:web --clean <name> --yes`. See
  [Running Multiple Instances](/contribution-guides/working-with-frontend#running-multiple-instances).
- Log in through the app after creating a test user, not only on the backend port. Otherwise Colibri has
  no user database and asset lookups fail.
- Accounting-update features need `ROTKI_ACCOUNTING_UPDATE=True` in the environment. It gates the backend
  endpoints, the Vite flag and the backend tests.
- Dev startup runs `uv sync --locked`, which drops the backend's `lint` dependency group. Restore it with
  `uv sync --python 3.14t --group lint` if you also work on the backend.
- To fake a backend response, patch `window.fetch` in the page. Do not write to the Pinia stores: that
  skips the login, task polling, schema parsing and the failure path. An async query needs three fakes:
  the call returns `{ task_id }`, `GET /tasks` lists the task, and `GET /tasks/<id>` returns the outcome.
- Before blaming the code: dev builds persist the Pinia stores to `sessionStorage` (clear
  `pinia.store.<id>`), only one tab can be active, and Vite can serve a stale module after rapid edits.
- Check changes to accounts, balances or the task orchestrator after logging out and in again.
- Measure layout at desktop width in the browser, for example with `getBoundingClientRect`. happy-dom
  cannot measure layout.

## Linting

Enable the git hooks once per clone:

```sh
pnpm run setup:hooks
```

The pre-commit hook runs `lint-staged`, which lints the staged files and the staged styles under
`app/src/`.

While you work, prefer report-only lint on the files you touched, and read the diff after any autofix.
Locale autofixes in particular can delete keys.

```sh
pnpm run lint:file:check src/modules/balances/use-balances-store.ts
pnpm run lint:file src/modules/balances/use-balances-store.ts
```

Before you push, run `pnpm run lint:all` (ESLint, styles and linked i18n keys), `pnpm run typecheck` and
`pnpm run knip`. Lint does not run knip.

Checks on changed files miss effects on other files:

- `lint-staged` lints only what is staged, so unstaged edits go unchecked. Use `lint:file:check` on the
  changed files.
- A check that finishes in a second or reports "no files found" did not run.
- Removing an export, a locale key or a dependency needs the full `pnpm run lint`, `pnpm run knip` and
  `pnpm run test:unit`.

In rotki, the slop rules from `@rotki/eslint-config` only inspect what changed since `HEAD~1` (set in
`frontend/eslint.config.js`), so older code is not reported. Fix what they report instead of disabling them: an `eslint-disable` for one becomes an unused
directive error once the line ages out. To sweep older code, set `slop: { inspection: { mode: 'full' } }` in
`frontend/eslint.config.js` temporarily, lint, and do not commit that change.

> [!NOTE]
> Lint warnings do not fail CI, but fix the ones in the code you touch, and do not add new ones.

## Code Organization

- **Modules**: application code is under `frontend/app/src/`. Put a feature's composables, types and
  `use-*-store.ts` files in `modules/<domain>/`, and its components in that module's `components/`
  directory. `modules/core/` and `modules/shell/` hold the cross-cutting code. Route pages are in `pages/`,
  Electron main-process code in `frontend/app/electron/`.
- **No barrel files**: do not create or extend `index.ts` files that re-export a module. The
  `@rotki/max-dependencies` rule caps a file at 20 imports; when you hit it, reduce the real dependencies or
  split the file along feature lines.
- **File size**: `.ts` files have a 400-line limit (specs, declarations and scripts are exempt). Split a
  file that reaches it instead of trimming its documentation. For `.vue` files, start looking for seams
  around 200 lines and have a reason not to split around 300.
- **Splitting**: extract behavior into a local composable first. Extract a template region into its own
  component when it has a responsibility of its own, not as a wrapper that only forwards props.
- **Risky splits**: first commit specs that pin the current behavior (each checked so that it can fail),
  then split without editing them. Keep global side effects (key handlers, route guards, `provide`) where
  they are.
- **One job each**: each composable and component should have one clear responsibility. Readability wins
  over brevity.
- **Settings and pages**: a new setting goes through the settings registry in `modules/settings/`, and a
  new page declares its drawer and search entry with `definePage({ meta: { nav: ... } })`. Routes are
  file-based; navigate by the generated route name. The "Settings and navigation" section of `AGENTS.md`
  has the steps.

## Behavior

- **Shared reactions live in one place**: a watcher, listener or poller that reacts to shared state goes
  in a shared composable or in app initialization. In a composable that many components call, it is
  registered once per caller; one setting change once sent 32 identical requests that way.
- **Failures reach the user**: staying silent is a decision, not a default. Use `isRequestCancellation`
  to tell the user's own cancels apart from real errors.
- **Requests**: keep the request queue's `maxConcurrent` at 6, the browser's per-host limit. Advisory
  lookups made per render (ENS, address names) go at low priority with a timeout. `dedupe` only merges
  concurrent duplicates; cache repeated requests in the composable.
- **Forms**: use `useForm` or `useModelForm` from `modules/core/form/` with zod schemas. Do not add a form
  library. Backend validation messages go through `setServerErrors`, never through a schema rule. In the
  history event forms, a field the form only carries along uses `carriedThrough()`
  (`event-field-schemas.ts`). Form specs assert through the exposed `validate()`.
- **Feedback**: show it inline where the action happened. Use a modal only when there is nowhere else to
  show it. Keep defensive disables in the UI even when the logic behind them is correct.
- **Accessibility**: keep the visible focus ring (no `outline-0` or `outline-hidden`). A button with a
  hidden label needs an `aria-label`.
- **Tables** go in `modules/core/table/TableFrame.vue`, not in a `RuiCard`.
- **Offline**: fonts and other assets are self-hosted, because the app must work offline.
- **Browser support**: the app targets Vite's default browser baseline, so avoid ES2025 APIs such as the
  iterator helpers (`.take()`) in `app/src/`.
- **UI library problems are fixed in the library**: no class overrides, `!` utilities, wrapper components
  or local patches to work around a `@rotki/ui-library` bug. Fix it in the library, try it in rotki with a
  local build, release it and bump it (see [Common Flows](#common-flows)). If you cannot release, open the
  library pull request and wait for a maintainer.
- **The premium bundle**: premium features live in a separate repository and use some app components
  (for example `AssetSelect`) and `en.json` keys. No typecheck covers that boundary. When you rename a
  prop the bundle uses, let the old attribute fall through `$attrs`, and give a new key the bundle reads an
  `i18n.te()` fallback.

## Vue

### Explicit Imports

Nothing is auto-imported. Import Vue, VueUse, Pinia, vue-router and vue-i18n APIs explicitly, and every
`Rui*` component a template uses from `@rotki/ui-library`, in one import together with any types from it.
Take `get` and `set` from `@vueuse/shared`, and the debounce and throttle helpers from
`@/modules/core/common/async/scoped-timers` instead of `@vueuse/core`.

```vue
<script setup lang="ts">
import { type DataTableColumn, RuiButton, RuiDataTable, RuiIcon } from '@rotki/ui-library';
import { get } from '@vueuse/shared';
import { computed } from 'vue';
</script>
```

### Explicit TypeScript Typing

- Give `ref<T>()`, `computed<T>()` and functions explicit types, return types included.
- For a ref that starts out undefined, use `ref<T>()` with no argument. Its type is already
  `Ref<T | undefined>`.
- Read and write refs with `get()` and `set()` instead of `.value`.
- Call `useI18n({ useScope: 'global' })` in the component or composable that needs translations. Do not
  pass `t` into a composable.
- Use `startPromise()` from `@shared/utils` for a promise you intentionally do not await, not `void`.

**Correct:**

```typescript
import type { User } from '@/modules/users/types';
import { startPromise } from '@shared/utils';
import { get, set } from '@vueuse/shared';
import { computed, ref } from 'vue';
import { useI18n } from 'vue-i18n';
import { useBalancesFetch } from '@/modules/balances/use-balances-fetch';

const isVisible = ref<boolean>(true);
const count = ref<number>(0);
const users = ref<User[]>([]);
const selectedUser = ref<User>(); // Ref<User | undefined>

const { t } = useI18n({ useScope: 'global' });
const { refreshBalances } = useBalancesFetch();

const isEven = computed<boolean>(() => get(count) % 2 === 0);

function getUserById(id: number): User | undefined {
  return get(users).find(user => user.id === id);
}

function updateCount(newValue: number): void {
  set(count, newValue);
}

startPromise(refreshBalances());
```

**Incorrect:**

```typescript
// ❌ Missing explicit types
const count = ref(0);
const items = ref([]);

// ❌ Missing useScope
const { t } = useI18n();

// ❌ .value instead of get()/set()
const isEven = computed(() => count.value % 2 === 0);

// ❌ Undefined spelled out in the type and the default
const newId = ref<number | undefined>(undefined);

// ❌ Missing return type
function getUserById(id: number) {
  return users.value.find(user => user.id === id);
}

// ❌ void for a floating promise
// eslint-disable-next-line no-void
void refreshBalances();
```

### Type Assertions and Enums

- Prefer type guards, `instanceof`, `satisfies` or discriminated unions over `as`. For a dynamic lookup,
  consider a typed `Map`.
- If an assertion is unavoidable at a boundary, keep it to one and justify it. Never go through `any` to get
  past lint.
- For a new enum-like type, use an `as const` object and a union derived from it. Leave existing enums alone
  unless you are already reworking that file.

```typescript
export const SyncStatus = {
  IDLE: 'idle',
  RUNNING: 'running',
  FAILED: 'failed',
} as const;

export type SyncStatus = typeof SyncStatus[keyof typeof SyncStatus];
```

### Setup Script Macros

Use the type-based form of the macros: `defineProps<{...}>()` and `defineEmits<{...}>()`, not
`defineProps({...})`.

Declare emits as named tuples, not with the older call-signature style:

```typescript
// ✅
const emit = defineEmits<{
  'update:msg': [msg: string];
}>();

// ❌ call-signature style
const emit = defineEmits<{
  (e: 'update:msg', msg: string): void;
}>();
```

#### Props

Destructure props with their defaults inline. Use factory functions for arrays and objects:

```typescript
const { title, count = 0, disabled = false, items = () => [] } = defineProps<{
  title: string;
  count?: number;
  disabled?: boolean;
  items?: string[];
}>();
```

Do not use `withDefaults` or `toRefs(props)` in new code.

A destructured prop is not reactive on its own. Pass it as a getter to a watcher or to a composable that
takes `MaybeRefOrGetter<T>`. Use `toRef(() => prop)` only when the consumer requires a `Ref`:

```typescript
const { category, chains } = defineProps<{ category: string; chains: string[] }>();

watch(() => category, refresh); // ✅ getter
useMyComposable(() => category); // ✅ MaybeRefOrGetter input
useOtherComposable(toRef(() => chains)); // ✅ only when the consumer requires a Ref
useMyComposable(toRef(() => category)); // ❌ toRef where a getter is enough
```

#### Composables

- Accept inputs as `MaybeRefOrGetter<T>` and read them with `toValue()`.
- Return refs as read-only. If a returned ref must be writable for `v-model`, prefix its name with `model`
  (for example `modelPrivacy`) instead of disabling the lint rule.
- In a watcher, register cleanup with `onWatcherCleanup()` instead of the callback's cleanup parameter.

#### defineModel

Use `defineModel` for `v-model` bindings instead of a prop and an `update:` emit:

```typescript
const modelValue = defineModel<string>({ required: true });
const selected = defineModel<number>('selected');
const filters = defineModel<Filters>('filters', { default: () => ({}) });
```

#### Template Refs

Use `useTemplateRef` for template refs:

```typescript
import { useTemplateRef } from 'vue';
import MyForm from './MyForm.vue';

const formRef = useTemplateRef<InstanceType<typeof MyForm>>('formRef');
```

```vue-html
<MyForm ref="formRef" />
```

Do not declare template refs with `ref<InstanceType<typeof MyForm>>()`.

#### useAttrs

Use `useAttrs()` only when the script needs the attributes. If only the template uses them, use `$attrs`.

### Setup Script Order

Order a setup script like this:

```typescript
// 1. Imports
import { get, set } from '@vueuse/shared';
import { storeToRefs } from 'pinia';
import { computed, onMounted, ref, watch } from 'vue';
import { useI18n } from 'vue-i18n';
import { useRoute, useRouter } from 'vue-router';
import { useTitle } from '@/modules/todos/use-title';
import { useTodoStore } from '@/modules/todos/use-todo-store';

// 2. Vue macros
defineOptions({
  inheritAttrs: false,
});

const { msg } = defineProps<{
  msg: string;
}>();

const emit = defineEmits<{
  'update:msg': [msg: string];
}>();

// 3. i18n and vue-router
const { t } = useI18n({ useScope: 'global' });
const router = useRouter();
const route = useRoute();

// 4. State
const counter = ref<number>(0);

// 5. Stores
const { todos } = storeToRefs(useTodoStore());

// 6. Composables
const { title } = useTitle();

// 7. Computed
const titleNumber = computed<string>(() => `${get(title)} ${get(counter)}`);

// 8. Methods
function increaseCounter(): void {
  set(counter, get(counter) + 1);
}

// 9. Watchers
watch(title, (title) => {
  emit('update:msg', title);
});

// 10. Lifecycle hooks
onMounted(() => {
  increaseCounter();
});

// 11. Exposed methods
defineExpose({
  increaseCounter,
});
```

### Pinia Store

Stores are synchronous and hold state only. Order them as state, computed getters, actions, then optional
watchers. Do not put async actions or API calls in a store: fetch in a separate composable and write the
result through a store action.

```typescript
// modules/counter/use-counter-store.ts
import { get, set } from '@vueuse/shared';
import { defineStore } from 'pinia';
import { computed, ref } from 'vue';

export const useCounterStore = defineStore('counter', () => {
  // 1. State
  const count = ref<number>(0);

  // 2. Getters
  const doubleCount = computed<number>(() => get(count) * 2);

  // 3. Actions
  function setCount(value: number): void {
    set(count, value);
  }

  function increment(): void {
    set(count, get(count) + 1);
  }

  return {
    count,
    doubleCount,
    increment,
    setCount,
  };
});
```

```typescript
// modules/counter/use-counter-fetch.ts
import { useCounterApi } from '@/modules/counter/use-counter-api';
import { useCounterStore } from '@/modules/counter/use-counter-store';

export function useCounterFetch(): { fetchCount: () => Promise<void> } {
  const { queryCount } = useCounterApi();
  const { setCount } = useCounterStore();

  async function fetchCount(): Promise<void> {
    setCount(await queryCount());
  }

  return { fetchCount };
}
```

### Styling

Style components with [Tailwind CSS](https://tailwindcss.com/) utility classes in the template. Avoid
scoped styles, CSS modules and BEM class names.

```vue
<template>
  <div class="flex items-center gap-2 p-4 rounded-lg bg-rui-grey-100">
    <span class="text-rui-text font-medium">{{ title }}</span>
  </div>
</template>
```

Use CSS modules (`<style module>`) only for `TransitionGroup` animations. When you change a component that
still uses scoped styles or CSS modules, consider moving it to Tailwind classes.

### Localization

- Keep the keys in the locale files (`en.json`, `es.json`, ...) in alphabetical order.
- Avoid dynamic translation keys: the linter cannot check them.

## Comments and TSDoc

Prefer to enforce an invariant with a type, a lint rule or a test, or to express it with a name or a
helper. When prose is still needed, document the invariant and the trap on the declaration, and move a note
repeated at several call sites to the shared helper. Do not narrate
the implementation or the history of the change.

- In TSDoc, write a summary, plus `@remarks`, `@param` and `@returns` only where they add something:
  units, sentinel values, what an absent value means. If you use `@param` tags, document every parameter.
  Do not document a `void` return.
- Do not add tags that repeat the name and type. `@param chain - the chain` is worse than no tag.
- A `//` comment that explains code is a last resort. A comment stranded in the middle of a function,
  especially a watcher, usually means the block should become a named, documented function.
- Never shorten a comment only to satisfy lint. `pnpm run audit:comments` lists comments worth a second
  look.

## Dependencies

### Adding New Dependencies

Pick dependencies from well-known, trusted sources, such as established Vue ecosystem and Nuxt
maintainers with a good track record. These tend to be better supported and updated more regularly.

If the functionality is simple enough and does not add much maintenance work, implement it in the codebase
instead of adding a dependency.

### Versions

Versions are pinned exactly. The frontend workspace declares them once in the `catalog:` section of
`frontend/pnpm-workspace.yaml`, and the packages refer to them with `catalog:`:

```yaml
# frontend/pnpm-workspace.yaml
catalog:
  some-package: 1.0.0
```

```json
{
  "dependencies": {
    "some-package": "catalog:"
  }
}
```

Never use a range such as `^1.0.0`. The workspace sets `saveExact`, so `pnpm add` writes exact versions.

pnpm refuses packages published less than 7 days ago (`minimumReleaseAge`). If an install fails on a fresh
release, wait or pick an older version. rotki's own packages (`@rotki/ui-library`, `@rotki/eslint-config`,
`@rotki/eslint-plugin`) are exempt. A `--config` override does not survive the next install; the only way
to take a release on the same day is a `minimumReleaseAgeExclude` entry.

### Upgrades and Removals

- The Renovate dependency dashboard can lag the registry by a week. Check npm for the newest version that
  is old enough.
- Versions held back are `allowedVersions` rules in `.github/renovate.json5`, each with the symptom that
  caused it. Add one when you hold a version back, and reproduce the symptom before lifting it. A Node
  out-of-memory error or a hang right after a bump often comes from the new version.
- When you remove a dependency, also update `app/scripts/chunk-groups.ts`; no check covers it. Do not
  remove one only because knip flags it: some are loaded by name at runtime. The i18n lint rule loads
  `@typescript-eslint/parser` that way and finds no keys at all without it.
- Keep the root `preinstall` script free of dependencies: pnpm runs it before installing anything.

## Common Flows

The examples assume the repositories are cloned next to each other:

```
repos/
├── rotki/          # rotki/rotki, frontend in rotki/frontend
├── ui-library/
├── eslint-config/
├── eslint-plugin/
└── rotki.com/
```

Adjust the relative paths if your layout differs.

### Changing the App

1. Branch off the latest `develop` of rotki/rotki (or `bugfixes` for a fix that goes into the next patch
   release).
2. Make the change under `frontend/app/src/`, following the conventions on this page, with tests next to
   the code.
3. Check it from `frontend/`: `pnpm run lint:file:check <paths>`, `pnpm run test:unit <paths>` and
   `pnpm run typecheck` while you work; `pnpm run lint:all` and `pnpm run knip` before you push.
4. For a UI change, check it in a running instance as well (see
   [Checking a Change in the Running App](#checking-a-change-in-the-running-app)).
5. Open the pull request against the branch you started from. Put related changes in one pull request as
   separate, focused commits; split out only a change that stands on its own, such as an independent bug
   fix.

### Trying an Unreleased Package Build in a Consumer

Use this to check a UI library, ESLint config or ESLint plugin change against rotki or rotki.com before it
is released.

1. Build the package and pack it into a tarball with a name you have not used before. pnpm reuses a tarball
   it has already seen under the same name, so a second pack with the same version would not be picked up.

   ```sh
   # ui-library
   pnpm run build:prod
   pnpm --filter @rotki/ui-library pack --out "$PWD/../rotki-ui-library-%v-$(date +%s).tgz"

   # eslint-config (packing runs the build)
   pnpm pack --out "$PWD/../rotki-eslint-config-%v-$(date +%s).tgz"

   # eslint-plugin
   pnpm run build
   pnpm pack --out "$PWD/../rotki-eslint-plugin-%v-$(date +%s).tgz"
   ```

2. In the consumer's `pnpm-workspace.yaml` (`frontend/pnpm-workspace.yaml` for rotki), point the package
   at the tarball. Either change its entry in the `catalog:` section, or add an entry to the existing
   `overrides:` section; both work. Paths are relative to the workspace directory:

   ```yaml
   catalog:
     # ...other entries
     '@rotki/ui-library': file:../../rotki-ui-library-3.4.1-1795790266.tgz
   ```

   pnpm no longer reads `pnpm.overrides` from `package.json`, so an override has to go in
   `pnpm-workspace.yaml`. To try an ESLint plugin change, point `@rotki/eslint-plugin` itself at the
   tarball: `@rotki/eslint-config` takes the plugin as a peer dependency and uses the copy the consumer
   installs.

3. Install and run what the change affects:

   ```sh
   pnpm install
   pnpm dev:web      # a UI library change
   pnpm run lint     # an ESLint config or plugin change
   ```

4. After each further change to the package, pack it again under a new name, update the path and install
   again.

5. When you are done, restore `pnpm-workspace.yaml` and run `pnpm install` to restore the lockfile. Never
   commit the tarball path.

The ESLint config's `AGENTS.md` describes a variant for measuring a config change: lint a copy of the
rotki frontend before and after, and compare the two reports.

### Adding a Component to the UI Library

1. Scaffold it in the UI library with `pnpm run new <directory> <ComponentName>`. This writes the `.vue`
   file, a spec and a story.
2. Export the component and its props type from `packages/ui-library/src/components/index.ts`, and give it
   a page in the example app and an e2e spec.
3. Try it in rotki with a packed build (see above) before you open the pull request.
4. Once it is released, bump `@rotki/ui-library` in rotki (see below) and use it there.

The library's `CONTRIBUTING.md` covers the layout, icons and the checks to run.

### Adding a Lint Rule

1. Scaffold the rule in the ESLint plugin with `pnpm run new <rule-id>`. This writes the rule, its test and
   its docs page.
2. Register the rule in `src/plugin.ts`; the scaffold does not. Set `meta.docs.recommendation` to choose
   the preset that enables it. A rule in `recommended` turns on for every consumer of that preset.
3. Write the tests and the docs page. Add `since: vX.Y.0` to the page's front matter with the version the
   rule will ship in, then run `pnpm run generate && pnpm run generate:index` to update the generated
   parts of the docs.
4. Run the rule against the rotki frontend with a packed build (see above) to see what it reports and how
   long it takes.
5. Once it is released, enable it where it belongs: in `@rotki/eslint-config` if every project should get
   it, or in rotki's `frontend/eslint.config.js` if only rotki should.

A rule about rotki's own domain code, with no use outside the app, goes in
`frontend/eslint-local-rules.js` in the rotki repository instead, under the `local/` namespace. Rules
that turn out to be general move to the plugin.

### Updating a Package in the Apps

After `@rotki/ui-library`, `@rotki/eslint-config` or `@rotki/eslint-plugin` is released:

1. In the consumer, set the new version in the `catalog:` section of `pnpm-workspace.yaml`
   (`frontend/pnpm-workspace.yaml` for rotki) and run `pnpm install`. The release cooldown does not apply
   to these packages, so a release from the same day installs.
2. Run lint, typecheck and the unit tests. Fix what the new version reports in a commit of its own, before
   the commit that bumps the version, so that every commit builds and passes.

### Releasing a Package

Releases of the packages are done by maintainers and are tag driven. `pnpm run release` (`bumpp`) bumps
the version and commits `chore: release vX.Y.Z`. Pushing the `v*` tag creates the GitHub release from the
commit subjects and waits for a maintainer to approve the npm publish.

- **ESLint config and plugin**: the release command also creates the tag, and the release commit and tag
  are pushed to `main` together.
- **UI library**: the release commit lands through a pull request (`pnpm run release --no-tag`), and the
  merged commit is tagged afterwards.

Each repository's `MAINTAINING.md` or `AGENTS.md` has the exact steps and its own rules for choosing
between a patch, a minor and a major.

### Troubleshooting

If the app shows stale or broken components, run `pnpm run clean:modules` and
`pnpm install --frozen-lockfile` from `frontend/`, then restart the dev server. The UI library's `main`
branch and rotki's `develop` branch are meant to work together, so after a library bump a cached build is
the most likely cause.
