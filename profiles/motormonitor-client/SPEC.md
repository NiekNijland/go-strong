# MotorMonitor client packages: Go spec

The Go ports (`<name>-go`) are third siblings of `<name>-php` and `<name>-rust`. Behaviour must be identical across the three. The Rust crate is the behavioural reference: read its `docs/resilience.md`, `src/support/transport.rs`, `src/support/stats.rs`, `src/config.rs`, `src/error.rs`, `src/parser/`, `src/data/` and `tests/` (and copy `tests/fixtures/` into `testdata/`). Where PHP and Rust disagree, Rust wins; report the difference.

## Repo and module

- Repo `<name>-go` in the same org as `<name>-rust` (private repos stay private; rdw-opendata is public). Module path `github.com/<org>/<name>-go`, package name = the short name (`marktplaats`).
- Layout: root package = client, config, errors, stats, transport, clock (`doc.go` has the package comment and a runnable `Example`). Subpackages only where Rust has a public module: `data` (value types and enums), `parser` (pure functions, fuzzed). `<name>test` subpackage = Rust's `testing` feature (`FakeClient`, `FakeClock`, `FakeTransport`, factories). `internal/` for everything else.
- Files: README.md, CHANGELOG.md, CONTRIBUTING.md, SECURITY.md, LICENSE.md, docs/ (same pages as the Rust crate, Go snippets), `.golangci.yml`, `.editorconfig`, `typos.toml`, `scripts/check.sh`, `.github/workflows/ci.yml` from go-strong templates. `go` directive 1.24. Version tags `v0.1.0` for the first release.

## API shape

```go
client, err := marktplaats.New(
    marktplaats.WithMaxRetries(2),
    marktplaats.WithRetryDelay(200*time.Millisecond),
    marktplaats.WithRequestTimeout(10*time.Second),
    marktplaats.WithRequestDelay(500*time.Millisecond),
    marktplaats.WithRequestDelayJitter(250*time.Millisecond),
    marktplaats.WithMaxRequestsPerWindow(100),
    marktplaats.WithProxyURL("socks5://127.0.0.1:9050"),
    marktplaats.WithDefaultHeaders(map[string]string{...}),
    marktplaats.WithTransport(t), // Transport interface
    marktplaats.WithClock(c),     // Clock interface
    marktplaats.WithCache(c), marktplaats.WithCacheTTL(time.Hour),
)
result, err := client.Search(ctx, query)   // method names mirror the Rust methods in PascalCase
```

- Functional options (`type Option func(*options)`), validated in `New` (returns `*ConfigError`-style wrapped `ErrInvalidConfig`). Same defaults and same option set as Rust `Config`; durations are `time.Duration`.
- `Client` is an interface-free concrete struct, safe for concurrent use. A small exported interface (`Marktplaats`-style, named like the Rust trait) exists for consumers to mock; `<name>test.FakeClient` implements it.
- `Transport` interface: `Do(ctx context.Context, req *Request) (*Response, error)`. Default transport uses `net/http` with its own cookie jar and manual redirect handling (`CheckRedirect` returns `http.ErrUseLastResponse`), timeout via context, optional proxy (`http`, `https`, `socks5` via `golang.org/x/net/proxy` only if needed).
- `Clock` interface: `Sleep(ctx context.Context, d time.Duration) error` and `Now() time.Time`. `FakeClock` records sleeps and never blocks.
- Every method takes `ctx` first; cancellation aborts retries and sleeps immediately with `ctx.Err()` wrapped.
- Streaming (`ListingStream` in Rust): iterator via `iter.Seq2[T, error]` (Go 1.23+).

## Errors

One exported type `*Error` with `Kind` (`KindClient`, `KindNotFound`, `KindGone`), `Message`, `Code` (HTTP status or 0), `Unwrap` to the cause. Sentinels `ErrClient`, `ErrNotFound`, `ErrGone`; `Error.Is` implements the hierarchy: Gone is NotFound is Client, so `errors.Is(err, ErrNotFound)` is true for Gone. Helpers `IsNotFound(err)`, `IsGone(err)`. Messages are identical to the PHP/Rust ones. Context errors are returned wrapped, not converted.

## Resilience (identical across languages)

Exponential backoff `retry_delay * 2^(attempt-1)` with plus or minus 25% jitter, never negative, `0` disables. Retry on transport errors and HTTP 403, 429, 5xx, `max_retries` retries (0 = one attempt). 403 clears session cookies before retrying. On 429 and 503 honour `Retry-After` (seconds or HTTP date) when larger than the backoff, capped at 60s. Redirects 301/302/303/307/308 followed manually up to 5 times, retry counter restarts per hop; missing `Location` or more than 5 returns a client error. `Set-Cookie` replayed on later requests, empty value deletes, `ResetSession()` clears. Request delay plus random jitter between operations, never before the first. `max_requests_per_window` exceeded returns a client error telling the caller to call `ResetStats()`. Status mapping: 200 success, 204 empty result, 410 Gone, 404 NotFound, else client error with the status code. Stats: `Requests, Successes, Failures (transport + 5xx), ContentFailures (other 4xx), Retries, SessionResets, LastRequestAt (time.Time, zero = none), TotalSleep (ms in docs)`; `Stats()` returns a copy, `ResetStats()` resets. Use a mutex or atomics; randomness behind an injectable `rand` source so tests are deterministic.

## Tests

Port every Rust test (client, parser, data, factories, fake client, documentation, search query, integration). Fixtures in `testdata/`. Resilience tests use `FakeClock` and a `FakeTransport` and assert exact sleep sequences. Fuzz targets for every parser. Live tests behind `//go:build live`, reading credentials from env (never from the repo). Coverage 85% or higher.

## Done means

`scripts/check.sh` (and `FULL=1`) exit 0 with zero `//nolint` that lack a reason, README and docs/ written, CI workflow in place, repo pushed to GitHub with CI green, nothing published to any registry.
