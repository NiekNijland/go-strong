---
name: go-strong
description: Niek's strict quality baseline for Go projects (libraries, apps and Laravel Go applications). Use when starting a Go project, adding quality gates/CI/lints to one, tightening an existing one, or reviewing Go code against the house standard. Provides drop-in config (golangci-lint v2, check script, CI) and the coding rules behind them. Includes the shared client spec for the MotorMonitor scraper packages.
---

# go-strong

High bar, zero warnings, every rule enforced by a tool. If a rule cannot be enforced by a tool, it is a review item, not a rule. Sibling of `rust-strong`.

## Apply to a project

1. Detect: `go.mod` is a library, binary or multi-module repo. Read it first.
2. Copy from `templates/` next to this file (never overwrite without diffing; merge into existing files): `.golangci.yml`, `.editorconfig`, `typos.toml`, `scripts/check.sh`, `.github/workflows/ci.yml`.
3. Set the `go` directive in `go.mod` to the minimum supported version and the same number in `ci.yml` (`GO_MIN`). Commit `go.sum`.
4. Replace the `local-prefixes` in `.golangci.yml` with the module's org.
5. Run `scripts/check.sh`. Fix everything. Do not add `//nolint` to silence a linter unless the linter is wrong for that spot; then use `//nolint:name // reason` (nolintlint requires both).
6. Existing codebase with many findings: do not lower the bar. Ratchet: enable the linter, record the count, fix in batches, never merge a change that raises the count.

## Gates (all must pass, in this order)

| # | Command | Replaces |
|---|---|---|
| 1 | `go mod tidy -diff` | composer.lock drift |
| 2 | `golangci-lint fmt --diff` (gofumpt + goimports) | Pint |
| 3 | `go vet ./...` | |
| 4 | `golangci-lint run ./...` (about 70 linters) | PHPStan + Rector |
| 5 | `go test -race -shuffle=on -count=1 ./...` | PHPUnit |
| 6 | `govulncheck ./...` | composer audit |
| 7 | `typos` | typo check |
| 8 | coverage floor 85% (CI, `FULL=1`) | |
| 9 | minimum Go version build (CI) | |

## Coding rules (enforced by the linters)

- Errors are values: wrap with `fmt.Errorf("doing x: %w", err)`, compare with `errors.Is`/`errors.As`, never by string. Exported sentinel errors (`ErrNotFound`) are `err113`-clean; error types end in `Error` (`errname`). No `panic` in library code, no printing (`forbidigo`).
- `context.Context` is the first parameter of anything that does I/O or waits, never stored in a struct (`containedctx`). Every external call has a timeout.
- No package-level mutable state and no `init()` (`gochecknoglobals`, `gochecknoinits`). Sentinel errors are the one allowed global.
- Accept interfaces, return concrete types. Interfaces are small, defined where they are used, named without `I`/`Interface`.
- Make illegal states unrepresentable: named types for ids and units, typed constants (iota) with exhaustive `switch`, constructors that validate (`New...` returns `(T, error)`), functional options for configuration.
- Every exported identifier has a doc comment starting with its name and ending in a period. Package comment in `doc.go`. Examples are `Example` functions (compiled and run).
- No named returns, no naked returns. Early returns, no `else` after return. Functions stay short and flat (cyclop 12, cognitive 18, 80 lines).
- Concurrency: every goroutine has an owner that waits for it, channels are closed by the sender, no goroutine leaks (`goleak` in tests for packages that start goroutines), `-race` always on.
- Tests: external test packages (`package x_test`, `testpackage`), `t.Parallel()` everywhere, table tests with named cases, `t.Helper()` in helpers, fixtures in `testdata/` (Go ignores that directory), no network in default runs (live tests behind `//go:build live` or `-tags live`), fuzz targets (`FuzzXxx`) for parsers.
- No comments that restate code. No em-dashes in text.
- Dependencies: standard library first. A new dependency needs a reason; `go mod why` must show it is used.

## Known trade-offs (decided, do not re-litigate)

- `fieldalignment` and `shadow` are off in govet: noise against readability.
- `wrapcheck` ignores the org's own packages, so internal errors are not double wrapped.
- Tests are exempt from `err113`, `funlen`, `dupl`, `goconst`, `mnd`, `wrapcheck`, `forbidigo`, `cyclop`, `gocognit`, `gochecknoglobals`, `forcetypeassert`.
- `ireturn`, `varnamelen`, `exhaustruct`, `lll`, `wsl` and `nlreturn` are not enabled: they fight idiomatic Go or gofumpt.

## Profiles

- `profiles/motormonitor-client/SPEC.md`: shared design and resilience spec for the MotorMonitor scraper clients (PHP, Rust, Go). Read it before porting or writing any of those packages.
- Laravel Go applications (https://laravel.com/go): use the same templates. Generated code in `bootstrap/` and `database/migrations/` may be excluded via `exclusions.paths` in `.golangci.yml`; keep handlers, jobs and models under the full set.

## Review checklist (not tool-enforceable)

Naming says what, not how. One responsibility per package. Error messages say what failed and with which input. No speculative generality. Exported surface as small as possible (`internal/` by default). Behaviour change has a test that fails without it.
