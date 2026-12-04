### Security
- Removed the `glob` dependency: launch ids for `mergeLaunches` are now read from the `rplaunch-*.tmp` files with the built-in `fs.readdirSync`. This also removes the vulnerable `minimatch` and `brace-expansion` packages. Addressed `glob` [CVE-2026-118773](https://www.cve.org/CVERecord?id=CVE-2026-118773), [CVE-2026-137196](https://www.cve.org/CVERecord?id=CVE-2026-137196); `minimatch` [CVE-2026-118764](https://www.cve.org/CVERecord?id=CVE-2026-118764), [CVE-2026-140006](https://www.cve.org/CVERecord?id=CVE-2026-140006); `brace-expansion` [CVE-2026-102276](https://www.cve.org/CVERecord?id=CVE-2026-102276), [CVE-2026-102277](https://www.cve.org/CVERecord?id=CVE-2026-102277), [CVE-2026-102278](https://www.cve.org/CVERecord?id=CVE-2026-102278).
- Updated `axios` to 1.22.0. Addressed [CVE-2026-101898](https://www.cve.org/CVERecord?id=CVE-2026-101898), [CVE-2026-101899](https://www.cve.org/CVERecord?id=CVE-2026-101899), [CVE-2026-101900](https://www.cve.org/CVERecord?id=CVE-2026-101900), [CVE-2026-101901](https://www.cve.org/CVERecord?id=CVE-2026-101901), [CVE-2026-101902](https://www.cve.org/CVERecord?id=CVE-2026-101902), [CVE-2026-101903](https://www.cve.org/CVERecord?id=CVE-2026-101903), [CVE-2026-101904](https://www.cve.org/CVERecord?id=CVE-2026-101904), [CVE-2026-101905](https://www.cve.org/CVERecord?id=CVE-2026-101905), [CVE-2026-101906](https://www.cve.org/CVERecord?id=CVE-2026-101906), [CVE-2026-101907](https://www.cve.org/CVERecord?id=CVE-2026-101907), [CVE-2026-101908](https://www.cve.org/CVERecord?id=CVE-2026-101908), [CVE-2026-101909](https://www.cve.org/CVERecord?id=CVE-2026-101909).
- Updated `follow-redirects` to 1.16.3. Addressed [CVE-2026-111755](https://www.cve.org/CVERecord?id=CVE-2026-111755), [CVE-2026-111756](https://www.cve.org/CVERecord?id=CVE-2026-111756), [CVE-2026-116689](https://www.cve.org/CVERecord?id=CVE-2026-116689).

## [5.6.0] - 2026-09-04
### Changed
- The client has been migrated to TypeScript. It now ships with bundled type
  definitions (no separate `@types` package required) and exposes constants,
  models and helpers via subpath imports (e.g.
  `@reportportal/client-javascript/constants`).
- **Breaking Change** Deep `lib/**` imports published up to 5.5.x (e.g.
  `require('@reportportal/client-javascript/lib/helpers')`) still resolve for Node,
  TypeScript and bundlers via the `exports` map, but are no longer backed by physical files.
  Tools that resolve imports by walking the filesystem instead of reading `exports` — most
  notably `eslint-import-resolver-node`, the default resolver of `eslint-plugin-import` —
  will report [`import/no-unresolved`](https://github.com/import-js/eslint-plugin-import/issues/1810) for these paths. Switch to the new subpath aliases
  (`constants`, `models`, `helpers`, `publicReportingAPI`) instead.
- **Breaking Change** Drop support of Node.js 14. The version [5.5.12](https://github.com/reportportal/client-javascript/releases/tag/v5.5.12) is the latest that supports it. The minimum supported Node.js version is now 16.0.0.
### Added
- `retry_of` property is now automatically included in the `startTestItem`
  request payload when `retry: true` and a previous attempt exists in the
  retry chain. This allows the ReportPortal backend to link retry chains
  efficiently, improving query performance for large test runs.

## [5.5.12] - 2026-07-06
### Changed
- Replaced the `uniqid` and `uuid` dependencies with the built-in `crypto.randomUUID()` for internal id generation, removing both external packages ([#210](https://github.com/reportportal/agent-js-playwright/issues/210)).
- Bumped the minimum supported Node.js version to 14.17.0 (required by `crypto.randomUUID`).

## [5.5.11] - 2026-05-22
### Added
- Google Analytics improvements.
### Security
- Updated versions of vulnerable packages (glob (minimatch ReDoS - [CWE-1333](https://cwe.mitre.org/data/definitions/1333.html), [CWE-407](https://cwe.mitre.org/data/definitions/407.html)), axios - [CVE-2026-25639](https://www.cve.org/CVERecord?id=CVE-2026-25639), diff, lodash).

## [5.5.10] - 2026-02-05
### Fixed
- TS definitions actualized with recent changes in client.

## [5.5.9] - 2026-02-05
### Fixed
- TS definitions provided, addresses [#252](https://github.com/reportportal/client-javascript/issues/252).
### Security
- Updated versions of vulnerable packages (glob - [CVE-2026-25547](https://www.cve.org/CVERecord?id=CVE-2026-25547), diff, lodash).

## [5.5.8] - 2025-12-19
### Added
- `skippedIsNotIssue` option to not mark skipped tests as 'To Investigate' in ReportPortal.
### Fixed
- Error for empty `restClientConfig` while using HTTP retries.

## [5.5.7] - 2025-12-09
### Changed
- Launch start debug logging improved.

## [5.5.6] - 2025-11-18
### Security
- Updated versions of vulnerable packages (glob).

## [5.5.5] - 2025-11-18
### Changed
- HTTP retries delay calculation to use exponential backoff strategy with jitter.
- HTTP retries condition to retry on axios timeout errors.
- http/https agents now use `keep-alive` by default.

## [5.5.4] - 2025-11-13
### Fixed
- The default agent params overriding via `restClientConfig.agent`. Fixes [agent-js-playwright#193](https://github.com/reportportal/agent-js-playwright/issues/193).

## [5.5.3] - 2025-11-06
### Changed
- Updated the version of `glob` to 11.0.3 to avoid unsupported dependencies.

## [5.5.2] - 2025-10-29
### Fixed
- Disable axios default proxy in case of custom proxy agent used.

## [5.5.1] - 2025-10-29
### Fixed
- Client errors when the `restClientConfig` not specified.

## [5.5.0] - 2025-10-28
### Added
- Full http/https proxy support with `noProxy` configuration, check [Proxy configuration options](https://github.com/reportportal/client-javascript?tab=readme-ov-file#proxy-configuration-options) for more details.

## [5.4.3] - 2025-10-20
### Added
- OAuth 2.0 Password Grant authentication, check [Authentication options](https://github.com/reportportal/client-javascript?tab=readme-ov-file#authentication-options) for more details.

## [5.4.2] - 2025-10-02
### Added
- Allow configuring the HTTP retry strategy via `restClientConfig.retry` and tune the default policy.
### Security
- Updated versions of vulnerable packages (axios).

## [5.4.1] - 2025-07-24
### Added
- TypeScript type definitions. Thanks to [@AlexGalichenko](https://github.com/AlexGalichenko).
### Security
- Updated versions of vulnerable packages (form-data).

## [5.4.0] - 2025-03-27
### Changed
- Revert time format back to milliseconds (based on [#217](https://github.com/reportportal/client-javascript/issues/217#issuecomment-2659843471)).
  This is also fixing the issue with agent installation on ARM processors.
### Security
- Updated versions of vulnerable packages (axios).

## [5.3.1] - 2025-01-31
### Fixed
- Updated the `checkConnect` method implementation to utilize the `GET launches` API endpoint, ensuring compatibility with both old and new API versions.

## [5.3.0] - 2024-09-23
### Changed
- The client now expects reporting the time for launches, test items and logs with microsecond precision in the ISO string format.
Thus, the `helpers.now` function is adjusted accordingly. Details about [supported](./README.md#time-format) formats.
For logs, microsecond precision is available on the UI from ReportPortal version 24.2.
### Security
- Updated versions of vulnerable packages (micromatch).

## [5.2.0] - 2024-09-17
### Changed
- **Breaking change** Drop support of Node.js 12. The version [5.1.4](https://github.com/reportportal/client-javascript/releases/tag/v5.1.4) is the latest that supports it.
- The client now creates an instance of the `axios` HTTP client in the constructor.
- The `HOST` HTTP header is added to all requests as it was skipped by the HTTP client.
### Fixed
- Allow using `restClientConfig` in `checkConnect()` method. Thanks to [stevez](https://github.com/stevez).
### Security
- Updated versions of vulnerable packages (braces).

## [5.1.4] - 2024-05-22
### Fixed
- Use correct launch search URL based on config mode while merging launches. Resolves [#200](https://github.com/reportportal/client-javascript/issues/200). Thanks to [hoangthanhtri](https://github.com/hoangthanhtri).
- Print launch UUID after merging launches. Resolves [#202](https://github.com/reportportal/client-javascript/issues/202). Thanks to [hoangthanhtri](https://github.com/hoangthanhtri).

## [5.1.3] - 2024-04-11
### Added
- Output launch UUID to file and ENV variable, thanks to [artsiomBandarenka](https://github.com/artsiomBandarenka). Addressed [#195](https://github.com/reportportal/client-javascript/issues/195), [#50](https://github.com/reportportal/agent-js-webdriverio/issues/50).
### Security
- Updated versions of vulnerable packages (follow-redirects).

## [5.1.2] - 2024-02-20
### Fixed
- Execution sequence for retried tests [#134](https://github.com/reportportal/agent-js-playwright/issues/134).

## [5.1.1] - 2024-01-23
### Added
- Debug logs for RestClient.

## [5.1.0] - 2024-01-19
### Changed
- **Breaking change** Drop support of Node.js 10. The version [5.0.15](https://github.com/reportportal/client-javascript/releases/tag/v5.0.15) is the latest that supports it.
### Security
- Updated versions of vulnerable packages (axios, follow-redirects).
### Deprecated
- Node.js 12 usage. This minor version is the latest that supports Node.js 12.

## [5.0.15] - 2023-11-20
### Added
- Logging link to the launch on its finish.
### Deprecated
- Node.js 10 usage. This version is the latest that supports Node.js 10.

## [5.0.14] - 2023-10-05
### Added
- `Promise.allSettled` polyfill to support NodeJS 10.
### Fixed
- Reporting is down on error with collect request on reporting start.
- Can not read property `realId` of undefined during reporting, resolves [#99](https://github.com/reportportal/agent-js-playwright/issues/99).

## [5.0.13] - 2023-08-28
### Added
- `launchUuidPrint` and `launchUuidPrintOutput` configuration options to ease integration with CI tools, by @HardNorth.

## [5.0.12] - 2023-06-19
### Changed
- `token` configuration option was renamed to `apiKey` to maintain common convention.

## [5.0.11] - 2023-06-01
### Fixed
- Request body logging has been removed by default for the HTTP client.

## [5.0.10] - 2023-04-30
### Fixed
- Node.js old versions support (client still supports Node.js >=10).

## [5.0.9] - 2023-04-29
### Changed
- A lot of package dependencies have been updated.
- Statistics engine updated on new contract.

## [5.0.8] - 2023-01-24
### Added
- `mergeOptions` parameter to `mergeLaunches` method.
- Dynamic page size for launch merge based on launches count, resolves [#86](https://github.com/reportportal/client-javascript/issues/86).
### Security
- Updated versions of vulnerable packages (json5, minimist).

## [5.0.7] - 2022-12-26
### Added
- The ability to see verbose logs in debug mode. To enable the debug mode, the `debug: true` flag should be specified in `params`.
### Security
- Updated versions of vulnerable packages (ajv, qs, follow-redirects, minimatch).

## [5.0.6] - 2022-01-13
### Fixed
- Security vulnerabilities (axios, path-parse, minimist)
### Changed
- Package size reduced

## [5.0.5] - 2021-05-25
### Added
- Possibility to change Axios Requests timeout (closes [#115](https://github.com/reportportal/client-javascript/issues/115))
### Changed
- Default timeout on Axios Requests increased to 30000ms
### Fixed
- [Issue](https://github.com/reportportal/client-javascript/issues/102) with self-signed certificate
- Security vulnerabilities (lodash, handlebars, hosted-git-info)

## [5.0.4] - 2021-04-29
### Added
- Timeout (default is 5000ms) on Axios Requests
### Fixed
- Security vulnerabilities ([axios](https://github.com/reportportal/client-javascript/issues/109))
- [Issue](https://github.com/reportportal/client-javascript/issues/94) with the finish of a non-existent test item

## [5.0.3] - 2020-11-09
### Added
- Environment variable

## [5.0.2] - 2020-08-27
### Fixed
- [Issue](https://github.com/reportportal/client-javascript/pull/91) with request headers
- Default status for suite/test items without children

## [5.0.1] - 2020-08-14
### Changed
- Packages publishing workflow improved
### Added
- The ability to disable google analytics

## [5.0.0] - 2020-06-09
### Added
- Full compatibility with ReportPortal version 5.* (see [reportportal releases](https://github.com/reportportal/reportportal/releases))
### Deprecated
- Previous package version (`reportportal-client`) will no longer supported by reportportal.io
