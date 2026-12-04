# AGENTS.md

`@reportportal/client-javascript`: the **HTTP client** (`RPClient`) every ReportPortal JS agent builds on (playwright, jest, cypress, mocha, vitest, jasmine, cucumber, webdriverio, postman, codecept). HTTP, retries, auth, proxy, config validation and the in-test reporting side channel live here, not in the agents. TypeScript → CommonJS; Node >= 16; Jest (ts-jest).

See `DEV_GUIDE.md` for the request pipeline, the `{ tempId, promise }` model, code patterns, and the subpath facades.

## Commands

| Task       | Command                                                                                               |
| ---------- | ----------------------------------------------------------------------------------------------------- |
| Install    | `npm install`                                                                                         |
| Build      | `npm run build` (clean, `tsc` to `build/`, then generate the subpath facades)                         |
| Typecheck  | `npm run typecheck` (`tsc --noEmit`)                                                                  |
| Lint       | `npm run lint` (ESLint + Prettier over `src/**/*.ts`); fix with `npm run format`                      |
| Test       | `npm test` (typecheck, then Jest); one file `npx jest __tests__/rest.spec.ts`; one test `-t "<name>"` |
| Coverage   | `npm run test:coverage` (global 80% threshold: branches, functions, lines, statements)                |
| Code graph | `npm run codegraph` (sync), `-- --force` (rebuild)                                                    |

CI (`.github/workflows/CI-pipeline.yml`, Node 16 / 18 / 20 / 22 / 24 matrix): `npm install` → `npm audit --audit-level=high --omit=dev` → build → lint → test:coverage.

## Rules & gotchas

**Client API**

- Every public `RPClient` item method returns `{ tempId, promise }`. `tempId` is a local handle, not the server UUID; agents keep it for parents and finish calls and never await the promise inline. Keep that shape for new methods.
- Requests are ordered by `tempId` chains inside the client (`map`, `itemRetriesChainMap`); `getPromiseFinishAllItems(launchTempId)` waits for everything under a launch. Clean entries up (`cleanMap`, `cleanItemRetriesChain`) or long runs leak memory.
- Don't throw into the agent's process: `getClientConfig` catches validation errors and `console.dir`s them. Keep failures logged, not thrown.

**HTTP, retries, auth**

- `src/rest.ts`: `DEFAULT_RETRY_ATTEMPTS = 6` with exponential backoff and jitter, `DEFAULT_MAX_CONNECTION_TIME_MS = 30000`. `SKIPPED_REST_CONFIG_KEYS` (`agent`, `retry`, `proxy`, `noProxy`) are not passed to axios on purpose.
- The OAuth interceptor (`oauth.ts` `attach()`) must be attached **before** `axiosRetry`, so every retry gets a fresh token.
- With `oauth` set, `apiKey` is optional. `token` is the deprecated alias of `apiKey` and logs a warning (`getApiKey`).
- Proxy: `proxyHelper.ts` honors `noProxy` and falls back to `HTTP(S)_PROXY`.

**Changing this repo affects every agent**

Agents pin the client with `~5.x` ranges, so a breaking change means a follow-up PR in each agent.

| Change                                     | Follow-ups                                           |
| ------------------------------------------ | ---------------------------------------------------- |
| Add / remove / rename an `RPClient` method | every agent that calls it                            |
| Change `getClientConfig` validation        | every agent README's config table                    |
| New `EVENTS.*` constant                    | agents that should expose it in their `ReportingApi` |
| Change the `finishTestItem` payload shape  | all agents                                           |
| Retry / timeout defaults                   | none (transparent); document in `README.md`          |
| New OAuth field                            | none; agents pass `oauth` through as-is              |

## Public contract

Users and every agent depend on these. Ask before changing any, and update `README.md` in the same change.

- `src/report-portal-client.ts` uses `export = RPClient`, so `require('@reportportal/client-javascript')` returns the class.
- `package.json#exports`: `.`, `./constants`, `./models`, `./helpers`, `./publicReportingAPI`, `./package.json`, plus the legacy `./lib/*` and `./lib/constants` aliases mapped to `build/`. Older agents still import `…/lib/helpers`, `…/lib/constants/events`, so **don't remove or rename the aliases**. A new subpath needs an entry in the facade script's `ALIASES` (DEV_GUIDE → Subpath facades).
- `PublicReportingAPI` static methods and the `rp:*` event names in `EVENTS` (agents subscribe with `process.on`).
- Config options validated by `getClientConfig`, `REPORTPORTAL_CLIENT_JS_NO_ANALYTICS`, and the `launchUuidPrintOutput` values (`OUTPUT_TYPES`).
- `package.json`: `main: ./build/report-portal-client`, `types`, `files`, `engines.node >=16.0.0`, scripts.

## Tests

- Jest (ts-jest with `tsconfig.spec.json`); specs match `__tests__/*.spec.ts`. Every `src/` change comes with a test.
- Mock axios / the REST layer as the existing specs do (`rest.spec.ts`, `report-portal-client.spec.ts`). Never hit a real ReportPortal.
- `npm test` runs `typecheck` first, so type errors fail the test run.

## Code graph

When `codegraph` MCP tools are available (`.codegraph/`, gitignored), prefer `codegraph_explore` before reading or editing symbols and check dependents. If results don't match disk, resync with `npm run codegraph` (`-- --force` to rebuild).

## Boundaries

**Always**

- Run `npm run lint`, `npm run build`, and `npm test` before calling a change done.
- Update `README.md` when a user-facing option, env var, or default changes.

**Ask first**

- Any [public contract](#public-contract) change, or anything in the follow-up table above.
- Adding, removing, or upgrading a dependency (runtime deps must pass `npm audit` on every Node in the CI matrix).
- Editing `CHANGELOG.md` ([keepachangelog](https://keepachangelog.com/en/1.1.0/); version and date headings are added at release time) or `VERSION` / `version_fragment`.

**Never**

- Read, print, or commit `.env*` files (ReportPortal credentials).
- Commit `build/`, `coverage/`, `*.tgz`, `.codegraph/` data, or the generated root facades (`helpers.js`, `constants.js`, `models.d.ts`, `publicReportingAPI.js`, …).
- Put contributor notes in `README.md` (published to npm; use `DEV_GUIDE.md`), or run `npm publish`.
- Branch from or target `master`: `develop` is the working branch, `master` the release branch.
