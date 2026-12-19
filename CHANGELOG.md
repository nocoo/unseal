# Changelog

## 0.3.8 — 2026-12-19

### Changed

- **Bun 1.5 Native Tooling Migration**: Migrated formatting, linting, typechecking, and unit tests to Bun 1.5 (`bun fmt`, `bun lint`, `bun check`, `bun test`) configured via `bunfig.toml`, replacing Biome, Vitest, `@vitest/coverage-v8`, TypeScript, and Husky (`@types/bun@1.5.0` added, `packageManager` set to `bun@1.5.0`, `tsconfig.test.json` updated to include `bun` types).
- **Git Hooks**: Replaced `.husky/` with zero-dependency `.githooks/` (`pre-commit` and `pre-push`).
- **CI Workflow**: Bumped `BUN_VERSION` to `1.5.0` and pinned `nocoo/base-ci` actions to `v2026.28` (`75d55d94f2e5`), adopting `bun-check`, `bun-lint-fmt`, and `bun-test`.
- **Formatting & Test Imports**: Switched test suites from `vitest` to `bun:test` (replacing `MockInstance` with `Mock` in `tests/index.test.ts`) and applied `bun fmt` import spacing across `src/` and `tests/`.

## 0.3.7 — 2026-12-19

### Changed

- **CI Security Maintenance**: Bump pinned `nocoo/base-ci` actions to `v2026.27` (`a8a318475855`).

## 0.3.5 — 2026-11-02

First published release since 0.3.0; 0.3.1–0.3.4 only bumped the version.

### Changed

- **`chalk` 5.6.2 → 6.0.1** — major bump, no API surface used here changed; chalk 6 requires Node.js ≥22, which the `engines` range already enforces.
- **`vitest` / `@vitest/coverage-v8` 4.1.11 → 5.0.5** — major bump, requires Node.js ≥22 and Vite ≥6.4. Dropped the stale `overrides` block (`@vitest/mocker`, `vite`, `nanoid`, `postcss`, `source-map-js`): it pinned vitest-4-era versions and left `@vitest/mocker` at 4.x while vitest 5 depends on 5.0.5. Resolution without the pins stays advisory-free per `osv-scanner --lockfile=bun.lock`.
- **`@biomejs/biome` 2.6.2 → 2.6.4**, **`@types/node` 26.6.5 → 26.6.6** — patch bumps; `biome.json` schema URL synced to 2.6.4.
- **`@inquirer/prompts` 8.7.4 → 8.7.5** and Node 20 dropped from `engines` (CI repinned to `base-ci` 2026-10-22) — carried over from the unpublished 0.3.1–0.3.4 bumps.

### Fixed

- **Un-awaited rejection assertion in `tests/index.test.ts`** — vitest 5 rejects async assertions that are not awaited; the prompt-error test now awaits `expect(...).rejects`.

## 0.3.0 — 2026-07-13

### Fixed

- **`exec.exitCode` could be `NaN` on spawn failure** — `child_process.execFile` reports `ENOENT`/`EACCES`/etc as a _string_ on `error.code`, and the previous `Number(code)` path produced `NaN`, violating the `ExecResult.exitCode: number` (finite integer) contract. Added `decodeExitCode()` that keeps numeric codes intact, parses numeric strings (`"3"` → 3), and collapses errno names + unknowns to 1. `stderr` also falls back to `error.message` when empty, not just when null — spawn failures produce empty-string stderr.

### Changed

- **Replaced ESLint stack with Biome** — `@biomejs/biome@2.5.3` handles lint, formatting, and import organisation; `eslint`, `@eslint/js`, `typescript-eslint`, and `jiti` removed. `bun run lint` / `lint:fix` / `format` all route through Biome. `noNonNullAssertion` + `noExplicitAny` promoted to `error` with no test-suite overrides.
- **TypeScript 6.0.3 → 7.0.2** — major bump, no source changes required.
- **Strict TS flags added** — `noImplicitOverride`, `noImplicitReturns`, `noFallthroughCasesInSwitch`, `noPropertyAccessFromIndexSignature`.
- **Tests now gated by typecheck** — new `tsconfig.test.json` extends the main config and adds `tests/` + `vitest.config.ts`; `bun run typecheck` now runs both projects in sequence, so pre-commit / CI catch type drift in test code too.
- **Coverage threshold 95% → 98%** — aligned with `docs/02-testing.md`. Actual coverage is 100% on all metrics.
- **Simplified `scanner.ts` option handling** — removed dead `?? DEFAULT_CONCURRENCY` recomputation and the unreachable `name === undefined` guard that only existed to satisfy the old `no-non-null-assertion` rule.

### Removed

- **Dead `bunfig.toml`** — `[test.coverageThreshold]` / `coverageSkipTestFiles` only apply to `bun test`; the project runs `vitest`, so the file had no effect.

### Docs

- Purged `UNSEAL_MOCK` / `mock-executor.ts` / `child_process.exec` references left over from v0.1.x — README project tree, `docs/01-architecture.md` structure + Testability seam, and `docs/02-testing.md` Atomic Commits Plan now reflect the actual `execFile` wrapper + `run()` overrides model.
- Synced the confirmation-flow narrative to today's checkbox-only implementation: no pre-scan confirmation, no `confirmUnseal()` second dialog, quarantined apps default to **checked**, Enter is the confirmation.
- Made the L2 subprocess-smoke section honest — the scripted-executor case is impossible across process boundaries, so the intended table now covers only what a real subprocess can observe (`--help`, `--version`, non-TTY).
- Dropped hard-coded test counts from the README (badge → "passing", body text → "全部测试") to eliminate stale-count churn.

### Quality

- **64 tests** across 7 files (+5). New `tests/exec.branches.test.ts` mocks `child_process.execFile` to cover null buffers, string errno names, numeric-string codes, and missing `error.code`.
- **Coverage: 100% statements / 100% branches / 100% functions / 100% lines** — every `/* v8 ignore */` comment removed except the still-unavoidable bin-entry block in `src/index.ts`.

## 0.2.0 — 2026-07-02

### Added

- **Debug scenario harness** — `bun run debug [scenario]` drives the full TUI against scripted in-memory app lists (mixed / all-quarantined / all-unsealed / with-unknown / with-failure / empty). Not shipped: `src/debug.ts` is a separate entry that `bun build` tree-shakes out of `dist/`.
- **Concurrent scanner** — `xattr` + `spctl` chains now run through a bounded worker pool (default 3). Wall-clock scan drops to roughly 1/3 on typical machines. Concurrency is configurable via `ScanOptions.concurrency`; the pool preserves per-app failure isolation and dispatch-order `onProgress` semantics.

### Changed

- **Default all quarantined apps to checked** — the multi-select opens with every quarantined app already selected; Enter proceeds with the full set unless the user unticks. Widened cursor↔circle spacing via a custom theme icon so the selection state is unambiguous.
- **Collapsed the CLI onto two alignment columns** — every non-inquirer line now sits at column 2 (matching inquirer body indent); only inquirer's question line uses column 0. All ✓/?/• bullets, section headers, warnings, and debug/help messages share the same vertical rule.
- **Removed the pre-scan `Y/n` confirmation** — launching `unseal` is itself the opt-in; Ctrl+C at any later step still bails cleanly.
- **Removed the second "Are you sure?" confirm before sudo** — the checkbox selection is the confirmation; Enter goes straight to the password prompt. If the user changes their mind at the password step, an empty password or Ctrl+C cancels.

### Removed

- **`UNSEAL_MOCK=1` flag and `src/mock-executor.ts`** — the new debug entry replaces this with cleaner isolation and richer scenario coverage.

### Fixed

- **CLI produces no output when installed via npm** (backported from 0.1.1) — kept documented here for completeness.

### Chore / Dependencies

- **TypeScript 5.9.3 → 6.0.3** — major bump, no code changes required.
- **Dev deps** — vitest & @vitest/coverage-v8 4.1.8 → 4.1.9; eslint 10.4.1 → 10.6.0; typescript-eslint 8.61.0 → 8.62.1; @types/node 22.19.21 → 26.1.0.
- `bun audit` and `osv-scanner` remain clean (zero advisories).

### Quality

- **59 tests** across 6 files (was 47), including a dedicated concurrency suite that asserts peak-in-flight caps, dispatch order, failure isolation under load, and per-app result mapping under interleaving.
- 100% line coverage; 96.55% branch coverage.

## 0.1.1 — 2026-03-31

### Fixed

- **CLI produces no output when installed via npm** — `isMainModule` detection failed because symlink path didn't match `import.meta.url`; now resolves symlinks with `realpathSync` before comparing

## 0.1.0 — 2026-03-31

Initial release.

### Features

- **Three-state quarantine detection** — Classify apps as `quarantined`, `unsealed`, or `unknown` via `xattr` inspection
- **Gatekeeper (spctl) check** — Filter out signed quarantined apps that macOS already trusts
- **Sudo privilege handling** — Detect existing root, prompt for elevation, fall back to per-app `sudo xattr`
- **TUI multi-select prompt** — Interactive three-section display (quarantined / unsealed / unknown) with batch selection
- **Scan confirmation prompt** — Ask before scanning with animated progress indicator
- **CLI flags** — `--help`, `--version`, `--path <dir>` for non-interactive use
- **Graceful Ctrl+C** — Clean cancellation without stack traces

### Quality

- 47 unit tests across 5 test files
- ESLint with typescript-eslint strict + stylistic (0 errors, 0 warnings)
- TypeScript strict mode with `tsc --noEmit` gate
- Husky pre-commit: tests + typecheck + lint
- Husky pre-push: gitleaks + osv-scanner (G2 security)
- GitHub Actions CI via `nocoo/ci` reusable workflow
