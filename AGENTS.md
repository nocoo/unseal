# unseal

macOS Node CLI (`dist/index.js`, built with Bun from TypeScript) that scans `/Applications` for `com.apple.quarantine` and batch-removes it after confirmation.
Docs: [README](README.md) · [Architecture](docs/01-architecture.md) · [Testing](docs/02-testing.md) · [Retrospective](Retrospective.md)

## Commands & Pitfalls

- No `.env` files or live credentials are required; standard build/check scripts live in `package.json`.
- `bun run test` runs the Vitest `L1` unit suite (not subprocess `L3`); `bun run debug` runs the manual interactive harness with mocked exec/scan.
- Install check-only hooks via `bun run prepare` (`.husky/`); optional `UNSEAL_L1_TIMEOUT_SEC` bounds pre-commit `L1` (requires coreutils `timeout`).

## Invariants

- Scan only first-level `/Applications/*.app`; removing `com.apple.quarantine` is not a security verdict and Gatekeeper/signatures can still block launch.
- Destructive execution requires an interactive TTY; piped or non-TTY stdin must exit safely without prompting or modifying apps.
- Pressing Enter in the checkbox prompt is the sole confirmation; `sudo` (`sudo -n true` -> `sudo -v`) checks only after confirmation, with no second prompt.
- Mock `xattr`/`spctl`/`sudo` via injected `Executor` in tests/CI and never touch `/Applications`; macOS-only logic still runs mocked unit tests on Linux CI.
- Keep Vitest coverage thresholds at 98% across statements, branches, functions, and lines (`vitest.config.ts`); never lower to 95%.
- Authoritative version is `package.json` `"version"` (`1.2.3`, displayed as `v1.2.3`); no local servers or Worker ports exist.
- No CD workflow; manual `npm publish` requires explicit authorization, maintainer auth, 98% coverage, clean lint, and a live PTY.

## Quality Exceptions

Follows `system1-quality` ([quality-slots.yml](.github/workflows/quality-slots.yml)); `quality / Z1: Gate` is required on `main`.

- `L1 Unit`: enforces `>= 98%` across 4 metrics on `src/**/*.ts` excluding `src/types.ts` and `src/debug.ts`, with no skipped or focused tests.
- `L2 Runtime`: `N/A` (not a Worker/platform runtime); `L4 E2E`: `N/A` (macOS CLI without browser UI).
- `L3 Integration`: `planned` (CLI subprocess smoke per [Testing](docs/02-testing.md)); `P1 Package`: `planned` (`ci:package`/`publint`/`attw` unwired).
