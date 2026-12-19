# unseal

macOS Node CLI (`dist/index.js`, built with Bun from TypeScript) that scans `/Applications` for `com.apple.quarantine` and batch-removes it after confirmation.
Docs: [README](README.md) · [Architecture](docs/01-architecture.md) · [Testing](docs/02-testing.md) · [Retrospective](Retrospective.md)

## Commands & Pitfalls

- No `.env` files or live credentials are required; standard build/check scripts live in `package.json`.
- `bun run test` runs the `bun test` `L1` unit suite (not subprocess `L3`); `bun run debug` runs the manual interactive harness with mocked exec/scan.
- `bun run check` runs `bun fmt --check --no-script`, `bun lint --no-script --max-warnings=0`, and `bun run typecheck` (`bun check` on `tsconfig.json` and `tsconfig.test.json`); config lives in `bunfig.toml`.
- Enable check-only hooks via `git config core.hooksPath .githooks` (`.githooks/pre-commit`, `.githooks/pre-push`); optional `UNSEAL_L1_TIMEOUT_SEC` bounds pre-commit `L1` (requires coreutils `timeout`).

## Invariants

- Scan only first-level `/Applications/*.app`; removing `com.apple.quarantine` is not a security verdict and Gatekeeper/signatures can still block launch.
- Destructive execution requires an interactive TTY; piped or non-TTY stdin must exit safely without prompting or modifying apps.
- Pressing Enter in the checkbox prompt is the sole confirmation; `sudo` (`sudo -n true` -> `sudo -v`) checks only after confirmation, with no second prompt.
- Mock `xattr`/`spctl`/`sudo` via injected `Executor` in tests/CI and never touch `/Applications`; macOS-only logic still runs mocked unit tests on Linux CI.
- Keep `L1` aggregate LCOV coverage >= 90% lines and >= 90% functions via `base-ci` `bun-test` (`lcov_gate.ts`, `source-globs: "src/**/*.ts"`, `exclude-globs: "src/types.ts,src/debug.ts"`). Note: `bun test --coverage` omits `BRF/BRH` branch records and ignores `/* v8 ignore */` comments (so `src/index.ts` bin entry lines count toward totals).
- Authoritative version is `package.json` `"version"`; no local servers or Worker ports exist.
- No CD workflow; manual `npm publish` requires explicit authorization, maintainer auth, passing `bun run check` + coverage gate, and a live PTY.

## Quality Exceptions

Follows `system1-quality` ([quality-slots.yml](.github/workflows/quality-slots.yml)); `quality / Z1: Gate` is required on `main`.

- `S2 Lint`: uses Bun 1.5 native `bun fmt` and `bun lint` (`maxWarnings = 0`, `bun:test/no-focused-tests`, `bun:test/no-disabled-tests`, `typescript/no-non-null-assertion`, `typescript/no-explicit-any`). Known Biome gaps without native equivalents: no CSS/HTML lint rules (N/A here, pure TS CLI), no `performance/noDelete` rule, and secret scanning (`security.noSecrets`) is delegated to G1 `gitleaks`.
- `L1 Unit`: enforces aggregate `>= 90%` lines and `>= 90%` functions via `lcov_gate.ts` on `src/**/*.ts` excluding `src/types.ts` and `src/debug.ts`, with no skipped or focused tests (branches N/A because Bun LCOV emits no `BRF/BRH`).
- `L2 Runtime`: `N/A` (not a Worker/platform runtime); `L4 E2E`: `N/A` (macOS CLI without browser UI).
- `L3 Integration`: `planned` (CLI subprocess smoke per [Testing](docs/02-testing.md)); `P1 Package`: `planned` (`ci:package`/`publint`/`attw` unwired).
