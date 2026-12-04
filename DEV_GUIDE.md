# Dev Guide

Internal notes for contributors. This content is intentionally kept out of
README.md, which is published to package registries.

## Architecture

### Request pipeline

```text
agent ── RPClient.startLaunch / startTestItem / sendLog / finishTestItem / finishLaunch
           │  builds the payload (helpers.ts), returns { tempId, promise } at once
           ▼
         RestClient (rest.ts): axios instance
           ├─ OAuth interceptor (oauth.ts), only when config.oauth is set   ← attached first
           └─ axios-retry: 6 attempts, exponential backoff + jitter         ← attached second
           ▼
         HTTPS → ReportPortal API (proxy via proxyHelper.ts)
```

### `tempId` model

| Call                                 | What happens                                                                                                                            |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| `startLaunch(obj)`                   | new `tempId` in `map`; with `obj.id` it joins an existing launch instead of creating one; prints the launch UUID when `launchUuidPrint` |
| `startTestItem(obj, launch, parent)` | waits for the parent's start promise, then POSTs; retries of the same item chain through `itemRetriesChainMap`                          |
| `sendLog(tempId, log, file?)`        | JSON log, or multipart (`sendLogWithFile` → `buildMultiPartStream`) when a file is attached                                             |
| `finishTestItem(tempId, obj)`        | waits for the item's children, then PUTs                                                                                                |
| `finishLaunch(tempId, obj)`          | waits for every item under the launch to finish, then PUTs                                                                              |
| `getPromiseFinishAllItems(launch)`   | resolves when everything under the launch has been sent                                                                                 |
| `mergeLaunches(opts)`                | merges launches recorded in `rplaunch-*.tmp` files (`isLaunchMergeRequired`)                                                            |

### Patterns in the code

- **Promise chains per item.** `map[tempId]` keeps the start / finish promises and children, so callers can fire requests in event order without awaiting.
- **Side channel for in-test APIs.** `PublicReportingAPI` (`src/publicReportingAPI.ts`) has static methods that `process.emit('rp:<event>', payload)`; agents in the same process listen with `process.on(EVENTS.*)`.
- **Validation that never throws.** `getClientConfig` (`src/commons/config.ts`) throws `ReportPortalRequiredOptionError` / `ReportPortalValidationError` internally and `console.dir`s them, so a bad config doesn't crash the user's run.
- **Statistics.** `src/statistics/` sends anonymous usage events; `REPORTPORTAL_CLIENT_JS_NO_ANALYTICS=1` turns them off.
- **Files.** `src/report-portal-client.ts` (`RPClient`), `src/rest.ts`, `src/oauth.ts`, `src/proxyHelper.ts`, `src/commons/config.ts`, `src/commons/errors.ts`, `src/publicReportingAPI.ts`, `src/constants/` (`EVENTS`, `STATUSES`, `LOG_LEVELS`, `LAUNCH_MODES`, `TEST_ITEM_TYPES`, merge and output types), `src/models/` (public TS types), `src/helpers.ts`, `src/statistics/`, `scripts/generate-resolver-facades.js`.

### Where to look

| Symptom                              | Look here first                                                               |
| ------------------------------------ | ----------------------------------------------------------------------------- |
| `401` with a valid key               | `rest.ts` headers, `RPClient` constructor (`Authorization`), `oauth.ts`       |
| OAuth token never refreshed          | interceptor order in `rest.ts`: `oauthInterceptor.attach` before `axiosRetry` |
| Timeouts / retry loop too aggressive | `rest.ts` `DEFAULT_RETRY_ATTEMPTS`, `retryCondition`, timeout                 |
| Missing required option not surfaced | `commons/config.ts` `getClientConfig` catch block                             |
| `restClientConfig` key ignored       | `rest.ts` `SKIPPED_REST_CONFIG_KEYS`                                          |
| Multipart log with file fails        | `buildMultiPartStream`, `sendLogWithFile`, `getRequestLogWithFile`            |
| Launch never finishes                | `getPromiseFinishAllItems`: an item promise never settles                     |
| Retried item appears as a new item   | `itemRetriesChainMap`, `calculateItemRetriesChainMapKey`                      |
| Memory grows over long runs          | `cleanMap`, `cleanItemRetriesChain`                                           |
| Agent can't resolve a subpath import | `package.json#exports` / `typesVersions`, the facade script                   |

## Subpath facades

`npm run build` compiles to `build/` and then runs `scripts/generate-resolver-facades.js`,
which writes a one-line re-export at each public subpath alias — `helpers.js`,
`constants.js`, `publicReportingAPI.js` — together with matching `.d.ts` files. `models` only
gets a `.d.ts` facade: `src/models/**` is TypeScript types with no runtime value (confirmed —
the compiled `build/models/*.js` files are all empty `__esModule` stubs), so
`package.json#exports["./models"]` has no `import` / `require` condition. Node enforces that
regardless of whether a `.js` file physically exists at the root, so writing one would just be
misleading. If a consumer's TypeScript setup runs with `isolatedModules` and they import from
`models` without `import type`, they'll now get `ERR_PACKAGE_PATH_NOT_EXPORTED` at runtime
instead of a silently-empty object — that's intentional; there are no known consumers of this
brand-new subpath yet, so this is the cheapest point to make the contract strict. If a genuine
runtime value ever needs to live under `models`, move it to `constants/` (like `MERGE_TYPES`,
which used to live here) instead of adding a runtime condition back.

Supported package imports resolve through the `exports` / `typesVersions` maps in
`package.json` straight to `build` for Node, TypeScript and bundlers; these files are never
on that path. They exist only for tools that resolve imports by walking the filesystem
instead of reading `exports`, chiefly `eslint-import-resolver-node` (the default resolver of
`eslint-plugin-import`), which otherwise reports `import/no-unresolved` for these subpath
imports and forces each consumer to configure an ignore.

The alias list in the script is intentionally fixed and small — it does not mirror every
internal module under `build`. Deep `lib/**` imports as published up to 5.5.x (e.g.
`require('@reportportal/client-javascript/lib/rest')`) resolve via the `exports` map for
Node, TypeScript and bundlers, but are **not** backed by a physical `lib/**` tree — a
filesystem-based resolver hitting one of those undocumented deep paths still needs a local
ignore. If you're bumping a first-party agent past this version and it imports
`@reportportal/client-javascript/lib/**` directly, switch it to the matching short alias in
the same PR rather than adding it here.

Everything the script writes is gitignored and removed by `npm run clean`. It recomputes
each facade's export style (`export *` vs `export =` vs default) from the real compiled
module on every build, so it can't silently drift the way a hand-written file could. When
you add a new top-level subpath to `exports`, add the matching entry to the `ALIASES` map in
the script.

## Code knowledge graph

This repo carries a local **code knowledge graph** ([colbymchenry/codegraph](https://github.com/colbymchenry/codegraph))
that the ReportPortal AI agents (and your own tooling) use to resolve symbols and
references without scanning raw files.

```bash
npm run codegraph             # build it the first time, fast incremental sync after
npm run codegraph -- --force  # rebuild from scratch
```

The graph lives in `.codegraph/codegraph.db` — it is **gitignored and local to your
machine** (only `.codegraph/.gitignore` is committed). It is a pure derivative of the
source, so regenerate it any time. The engine is fetched on demand via `npx`, so there
is no added project dependency.
