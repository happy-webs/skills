# Go Agent Pitfalls, Strict Verification Gates & Porting Discipline

This reference distills deterministic Go guardrails, porting-strategy checks,
strict `golangci-lint` v2 configuration, and build/test hygiene for AI-led Go
migrations. It complements
[pgo_and_telemetry_guide.md](pgo_and_telemetry_guide.md) and works with
standard Go tooling alone (or with `ohmygo` CLI when installed).

## Table of Contents

-   [1. Profile First, Pick a Strategy & When NOT to Rewrite](#1-profile-first-pick-a-strategy--when-not-to-rewrite)
-   [2. Agent Go Pitfalls & Hard Invariants](#2-agent-go-pitfalls--hard-invariants)
-   [3. Strict `golangci-lint` v2 Config & Honest Verification Gates](#3-strict-golangci-lint-v2-config--honest-verification-gates)
-   [4. Golden Files & Differential Fuzzing for Parity](#4-golden-files--differential-fuzzing-for-parity)
-   [5. Fast Inner Loop, cgo & Build Cache Hygiene](#5-fast-inner-loop-cgo--build-cache-hygiene)

--------------------------------------------------------------------------------

## 1. Profile First, Pick a Strategy & When NOT to Rewrite

Do not rewrite a codebase blindly. Before scaffolding Go packages in Stage 1,
verify that a Go port is the right move and pick the narrowest strategy that
delivers the goal.

### Profile First

Measure where the legacy implementation actually spends time:

-   **CPU / business logic / allocation churn**: strong candidate for Go.
-   **Waiting on I/O, DB queries, external APIs, or coarse locks**: fix the
    design first; porting the same blocking calls to Go rarely moves the needle.
-   For existing Go services being tuned, check `GOMEMLIMIT` and `GOGC` before
    rewriting hot subsystems.

### Pick a Porting Strategy

Situation                                     | Recommended Strategy
:-------------------------------------------- | :---------------------------------------------------------------------------------
A few hot functions in an otherwise fine app  | Port only those functions behind a small, clean boundary/seam.
A service or module that must move            | **Strangler fig**: build Go beside legacy and route traffic/cases behind a flag.
Batch job, simulation, or CLI tool            | Port end-to-end and verify output parity across a corpus of real inputs / seeds.

### When NOT to Rewrite

Pause and flag the risk to the user if any of these hold:

-   The workload is I/O-, database-, or network-bound.
-   The target code is cold (barely appears in profiles).
-   No reference outputs or real inputs can be captured to prove parity.
-   The legacy codebase is changing rapidly (the port will chase a moving target).
-   A maintained Go library already solves the problem (adopt instead of porting).
-   The performance/safety target is already met.

--------------------------------------------------------------------------------

## 2. Agent Go Pitfalls & Hard Invariants

AI agents frequently produce Go that compiles and passes `go vet` yet leaks
resources, drops errors, or fails under load. Enforce these invariants on every
non-test `.go` file:

1.  **No ignored errors**: Never write `_ = f()` or `v, _ := f()` on a fallible
    call outside tests. Handle the error, return it wrapped with `%w`, or add an
    explicit justification comment (`//nolint:errcheck // <reason>`).
2.  **Wrap errors with `%w`, not `%v`**: `fmt.Errorf("load user %d: %w", id, err)`
    preserves `errors.Is` and `errors.As`. Use `%v` only when intentionally
    hiding the underlying cause. Name sentinel errors `ErrX` via `errors.New`.
3.  **No `panic` in library packages**: Return `error` on bad input or runtime
    failures. Reserve `panic` for `main`, `Must*` helpers, tests, and truly
    unrecoverable programmer invariants. Remove any `panic("TODO")` stubs.
4.  **Context discipline**: Pass `ctx context.Context` as the **first**
    parameter and propagate it down. Never call `context.Background()` inside a
    function or HTTP handler that already receives a `ctx` (use `r.Context()`).
    Reserve `context.Background()` for `main`, tests, and background roots.
5.  **Every goroutine has a stop path & bounded concurrency**:
    -   Select on `ctx.Done()` or a closed channel so goroutines cannot leak.
    -   Never spawn unbounded goroutines in a loop (`for _, j := range jobs { go handle(j) }`).
        Use `golang.org/x/sync/errgroup` with `g.SetLimit(N)` or a semaphore.
6.  **No `defer` inside loops**: Deferred calls run at function exit, piling up
    open file descriptors or locks until the loop finishes. Move the loop body
    into a helper function or close explicitly per iteration.
7.  **No `time.After` inside hot loops**: Each iteration allocates a new timer.
    Create one `time.NewTimer` outside the loop, `defer timer.Stop()`, and drain
    / `Reset` it inside the loop (or use context deadlines).
8.  **Never copy `sync` primitives**: Types holding `sync.Mutex`, `sync.RWMutex`,
    or `sync.WaitGroup` must use pointer receivers and be passed by pointer.
9.  **No side effects in `init()`**: `init()` may only register static values.
    Never read env vars, open files/DB connections, hit the network, or start
    goroutines in `init()`. Wire dependencies via explicit constructors from
    `main`.
10. **Avoid `any` / `interface{}` sprawl**: Prefer concrete structs or generics
    (`func Get[V any](...)`). Use `any` only at true dynamic boundaries (e.g.,
    unstructured JSON).
11. **Initialize maps & check Go version for loop variables**: Always initialize
    maps with `make` or a literal before writing (writing to a `nil` map panics).
    Confirm `go.mod` declares `go 1.22` or later before relying on per-iteration
    loop variables in closures.
12. **No stray debug prints & no bare `//nolint`**: Never leave `fmt.Print*` or
    builtin `println` in library packages (use `log/slog` or return values).
    Every suppression must name the linter and reason:
    `//nolint:gosec // G304: path validated against allowed root above`.

--------------------------------------------------------------------------------

## 3. Strict `golangci-lint` v2 Config & Honest Verification Gates

Do not rely on `go vet` alone. Drop this `.golangci.yml` (v2 schema) into the
migrated Go module root so mechanical pitfalls are caught automatically:

```yaml
version: "2"

linters:
  default: none
  enable:
    - bodyclose      # HTTP response bodies get closed
    - contextcheck   # ctx is passed down, not replaced with Background()
    - errcheck       # returned errors and type assertions are handled
    - errorlint      # %w wrapping, errors.Is / errors.As
    - gocritic       # common bug and style patterns
    - gosec          # security (SQL concat, weak crypto, file perms, int overflow)
    - govet          # go vet analyzers (copylocks, printf, unreachable)
    - ineffassign    # assignments that are never read
    - nilerr         # returning nil after checking err != nil
    - noctx          # HTTP requests carry a context
    - revive         # exported API doc comments and naming
    - staticcheck    # broad correctness and simplification checks
    - unused         # dead code
  settings:
    errcheck:
      check-type-assertions: true
  exclusions:
    rules:
      - path: _test\.go
        linters: [errcheck, gosec]

formatters:
  enable:
    - gofmt
    - goimports
```

### Complete Verification Gate Command Suite

Run every step before declaring Stage 2 done:

```bash
# 1. Formatting (empty output = clean)
gofmt -l .
command -v goimports >/dev/null && goimports -l .

# 2. Static analysis & strict lint
go vet ./...
command -v golangci-lint >/dev/null && golangci-lint run

# 3. Tests with race detector, order shuffling, and no stale cache
go test -race -shuffle=on -count=1 -coverprofile=coverage.out ./...
go tool cover -func=coverage.out | tail -n 1

# 4. Reachable vulnerability scan & module hygiene
command -v govulncheck >/dev/null && govulncheck ./...
go mod tidy -diff
go mod verify
```

### Optional `ohmygo` CLI Integration

If `ohmygo` (`github.com/boracomet/ohmyGO`) is installed on the host, you may
run its zero-compile AST audit and unified gate in addition to the commands
above:

```bash
ohmygo audit --json --cwd .
ohmygo fix --apply --cwd .   # mechanically rewrites %v -> %w wraps
ohmygo gate --json --cwd .   # exit 0 = clean, exit 2 = blocking finding
```

### Honest Verification Rule (`degraded` != `pass`)

Never report a verification gate as **passed** if a tool was missing or skipped
(e.g., `golangci-lint` or `govulncheck` not installed, or `-race` skipped
because `CGO_ENABLED=0`). Explicitly report skipped/unavailable checks as
**`degraded`** in the final summary and telemetry notes.

--------------------------------------------------------------------------------

## 4. Golden Files & Differential Fuzzing for Parity

### Golden File Pattern (`testdata/*.golden`)

For deterministic CLI, parser, or renderer ports, capture legacy outputs as
golden fixtures and compare with a `-update` flag:

```go
var update = flag.Bool("update", false, "rewrite golden files from current output")

func TestParityGolden(t *testing.T) {
    for _, name := range []string{"simple", "nested", "edge"} {
        t.Run(name, func(t *testing.T) {
            in, err := os.ReadFile(filepath.Join("testdata", name+".in"))
            if err != nil {
                t.Fatal(err)
            }
            got := Transform(in)
            golden := filepath.Join("testdata", name+".golden")
            if *update {
                if err := os.WriteFile(golden, got, 0o644); err != nil {
                    t.Fatal(err)
                }
            }
            want, err := os.ReadFile(golden)
            if err != nil {
                t.Fatal(err)
            }
            if !bytes.Equal(got, want) {
                t.Fatalf("mismatch vs %s:\n got: %q\nwant: %q", golden, got, want)
            }
        })
    }
}
```

Review golden diffs carefully; never run `-update` blindly to silence a failing
test.

### Side-by-Side Differential Fuzzing

When both implementations can be invoked on the same input (or via a test
oracle), add a native `Fuzz*` target to find edge-case divergences:

```go
func FuzzParity(f *testing.F) {
    f.Add([]byte("seed-input"))
    f.Fuzz(func(t *testing.T, in []byte) {
        if !bytes.Equal(NewImpl(in), legacyOracle(in)) {
            t.Fatalf("divergence on %q", in)
        }
    })
}
```

--------------------------------------------------------------------------------

## 5. Fast Inner Loop, cgo & Build Cache Hygiene

-   **Targeted test flags**:
    -   Anchor `-run` regexes (`go test -run '^TestParse$/empty_input' ./internal/parse`) to avoid matching sibling tests.
    -   Use `-count=1` to bypass Go's test cache whenever results depend on env vars, fixtures, or external state.
    -   Use `-shuffle=on` (and replay failures with `-shuffle=<seed>`) to catch order-dependent tests.
    -   Use `-failfast` during inner-loop debugging and `-short` to skip slow integration tests.
    -   For multi-module workspaces using `go.work`, verify release behavior with `GOWORK=off go test ./...`.
-   **`CGO_ENABLED` & cgo caveats**:
    -   Build release binaries with `CGO_ENABLED=0` for static, easily cross-compiled binaries.
    -   Remember `-race` requires `CGO_ENABLED=1` on most platforms (watch for `GOFLAGS` conflicts like `-race` combined with `CGO_ENABLED=0`).
    -   Crossing the cgo boundary costs tens of nanoseconds per call and blocking C calls pin OS threads — avoid cgo in tight loops.
-   **Build cache & host hygiene**:
    -   Inspect toolchain state with `go env GOCACHE GOMODCACHE GOFLAGS GOMAXPROCS`.
    -   Never pass `-a` routinely (it rebuilds the standard library and busts the cache).
    -   Cap `GOMAXPROCS=4` (or similar) when running multiple agents or parallel tests on a shared laptop so the host stays responsive.
    -   Keep compiled binaries in a gitignored `bin/` directory — never leave stray binaries in the repo root.
