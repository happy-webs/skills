# Go Engineering Standards, Blueprint Spec, PGO Pipeline & Telemetry Reference

This reference provides the core Go engineering standards, 6-section
Architectural Blueprint specification, exact command recipes for recording
continuous migration telemetry via [`scripts/telemetry.py`](../scripts/telemetry.py),
and Go's native Profile-Guided Optimization (PGO) pipeline.

## Table of Contents

-   [1. Core Go Engineering & Verification Standards](#1-core-go-engineering--verification-standards)
-   [2. Stage 1 Architectural Blueprint Specification (6 Sections)](#2-stage-1-architectural-blueprint-specification-6-sections)
-   [3. Continuous Telemetry Lifecycle (`scripts/telemetry.py`)](#3-continuous-telemetry-lifecycle-scriptstelemetrypy)
    -   [Step A: Initialize Telemetry & Scan Legacy Codebase (`discovery` Bucket)](#step-a-initialize-telemetry--scan-legacy-codebase-discovery-bucket)
    -   [Step B: Log Opportunities & Latent Legacy Bugs (`blueprint` Bucket)](#step-b-log-opportunities--latent-legacy-bugs-blueprint-bucket)
    -   [Step C: Pure Go Rewrite & Zero-Alloc Tuning (`rewrite` Bucket)](#step-c-pure-go-rewrite--zero-alloc-tuning-rewrite-bucket)
    -   [Step D: Log Every Test Run, Race Check & Self-Healing Fix (`test_heal` Bucket)](#step-d-log-every-test-run-race-check--self-healing-fix-test_heal-bucket)
    -   [Step E: Log A/B Differential Parity Iterations (`parity` Bucket)](#step-e-log-ab-differential-parity-iterations-parity-bucket)
-   [4. Native Go Profile-Guided Optimization (PGO) Workflow (`pgo_bench` Bucket)](#4-native-go-profile-guided-optimization-pgo-workflow-pgo_bench-bucket)
-   [5. Final Census, First-Person Story & Infographic Generation](#5-final-census-first-person-story--infographic-generation)

--------------------------------------------------------------------------------

## 1. Core Go Engineering & Verification Standards

Every architectural decision in Stage 1 and every package implemented in Stage 2
should follow these seven Go-native engineering objectives:

### 1.1 Memory & Concurrency Safety (Pure Go, Zero `unsafe`, Zero Data Races)

-   **Pure Go by default**: Avoid `import "unsafe"` and `import "C"` (cgo).
    Replace legacy raw pointers, manual `malloc`/`new`/`free`, unchecked buffer
    indexing, and mutable global state with typed slices, explicit structs, and
    injected dependencies. Any unavoidable `unsafe` or `cgo` boundary must be
    isolated in a single file and explicitly documented.
-   **Race-free concurrency**: Every concurrent path must pass
    `go test -race -shuffle=on -count=1 ./...` with `0` data races (note
    `-race` requires `CGO_ENABLED=1`, while static release builds use
    `CGO_ENABLED=0`). Protect shared state via ownership/channels or explicit
    `sync.Mutex`/`sync/atomic` (always pointer receivers — never copy `sync`
    values), propagate `context.Context` as the first parameter (never
    `context.Background()` in request paths), bound goroutines with
    `errgroup.SetLimit`, and ensure every spawned goroutine selects on
    `ctx.Done()` or a closed channel.
-   **Explicit error handling & resource hygiene**: Never silently discard
    errors (`_ = f()`). Wrap contextual errors with
    `fmt.Errorf("context: %w", err)` so callers can match with `errors.Is` and
    `errors.As`. Avoid `panic` and `fmt.Print*` in library packages, avoid
    `defer` and `time.After` inside loops, keep side effects out of `init()`,
    and require a reason on every suppression (`//nolint:<linter> // <reason>`).
    See [go_pitfalls_and_gates.md](go_pitfalls_and_gates.md) for the full
    pitfall catalogue.

### 1.2 4-Stage Go Performance Staircase & Native PGO

Track and benchmark performance across four explicit checkpoints so the
contribution of each optimization technique is isolated and quantified:

1.  **Legacy Baseline (`legacy_baseline`)**: Original implementation (`1.0x`),
    measured wall-clock runtime (ms) and peak RSS (MB).
2.  **Idiomatic Pure Go (`idiomatic_go`)**: Clean, readable, race-free Go port
    with clear package boundaries and explicit error handling.
3.  **Zero-Alloc & Cache-Friendly Tuning (`zero_alloc_tuned`)**:
    -   Inspect heap escapes via `go build -gcflags='-m' ./...` and keep hot
        values on the stack.
    -   Pre-allocate slices (`make([]T, 0, n)`), reuse scratch buffers via
        `sync.Pool`, use flat contiguous slices / Struct-of-Arrays (SoA) layouts
        for tight numerical loops, and hoist bounds checks (`_ = buf[n-1]`).
    -   Verify allocation reductions with `go test -bench=. -benchmem ./...`
        (and `benchstat` when installed), targeting `0 allocs/op` on hot paths.
    -   Where the workload is parallelizable, apply bounded worker pools or
        `errgroup` while preserving deterministic output order.
4.  **Native Go PGO (`pgo_optimized`)**: Collect representative CPU profiles
    into `default.pgo`, merge with `go tool pprof -proto`, and rebuild with
    `go build -pgo=auto -trimpath -ldflags="-s -w"` so the Go compiler performs
    profile-guided inlining and devirtualization.

### 1.3 API, Package & Cognitive Simplification

-   Follow idiomatic Go package design: small, cohesive packages named after
    what they provide (not `utils`/`helpers`/`common`), accept interfaces and
    return concrete structs, and keep `internal/` for private implementation
    details.
-   Reduce average function length and maximum nesting depth using guard
    clauses, early returns (`if err != nil { return err }`), and focused helper
    methods.

### 1.4 Modular Rebalancing & File Hygiene (`<= 400` LOC)

-   Keep individual non-test `.go` source files focused and readable: target
    **<= 400 lines of code (LOC)** per file (hard ceiling: **600 LOC**) by
    decomposing monolithic legacy files into cohesive Go files and packages.

### 1.5 Comprehensive GoDoc & Runnable Examples (`+X%` Docs)

-   Add a package doc comment (`// Package <name> ...`) and GoDoc comments on
    every exported type, constant, function, and method, explaining invariants,
    units, concurrency safety, and error conditions.
-   Include runnable `Example*` functions with `// Output:` assertions in
    `*_test.go` files so documentation examples are compiled and verified by
    `go test ./...`.

### 1.6 Bounded Verification Crucible & Self-Healing Telemetry

-   Target **>= 90% statement coverage** measured via
    `go test -race -shuffle=on -count=1 -coverprofile=coverage.out ./...` and
    `go tool cover -func=coverage.out`.
-   Combine table-driven unit/integration tests, runnable `Example*` doc-tests,
    golden file fixtures (`testdata/*.golden`), and native Go fuzz tests
    (`func Fuzz*(f *testing.F)`).
-   Run `gofmt -l .`, `go vet ./...`, `go mod tidy -diff`, `go mod verify`,
    plus `golangci-lint run` (using the v2 `.golangci.yml` in
    [go_pitfalls_and_gates.md](go_pitfalls_and_gates.md)) and
    `govulncheck ./...` if installed, targeting `0` warnings. Report any
    missing/skipped tool honestly as `degraded`, never `pass`.
-   **Log every test run transparently (up to 5 self-healing iterations)**: when
    initial test runs fail (`X%` failed), record the failure count, race count,
    root cause, and self-healing fix via `scripts/telemetry.py log-test-run`
    before rebuilding and re-testing.

### 1.7 Numerical / Epsilon Parity & Determinism

-   Execute both the legacy baseline and the compiled Go binary side-by-side
    across `N` deterministic seeds.
-   Beware Go-specific nondeterminism traps: Go randomizes `map` iteration order
    deliberately — always sort map keys before serializing, reducing, or
    emitting output! Similarly, collect concurrent worker results into indexed
    slots rather than unordered channel arrival order.
-   Log every parity check (`scripts/telemetry.py log-parity-run`), bisect and
    repair any algorithmic, PRNG, or ordering discrepancy, and verify parity
    within a documented epsilon tolerance (`--max-abs-error`).

--------------------------------------------------------------------------------

## 2. Stage 1 Architectural Blueprint Specification (6 Sections)

Structure the Stage 1 Markdown blueprint into these six sections:

1.  **Codebase Audit, Legacy Census & Latent Bugs Discovered**:
    -   Present the automated baseline census from `migration_telemetry.json`
        (total LOC, comment %, max file LOC, nesting depth, memory/state
        hazards).
    -   Highlight **Latent Bugs & Undefined Behaviors** uncovered in the
        original code (e.g., uninitialized memory, unchecked division by zero,
        race conditions, swallowed errors, float precision loss, off-by-one
        boundary reads) with exact file and line references.
2.  **Target Pure Go Architecture & Package Graph**:
    -   Proposed Go module layout (`go.mod`, `cmd/`, `internal/`, public
        packages if needed; `0` `unsafe`, `0` `cgo`, every production file
        `<= 400` LOC target).
    -   **Mapping Table** showing where legacy files, classes, and functions
        relocate:

        Legacy File & Symbol (`{legacy_language}`) | Target Go Package & Type/Func          | Transformation & LOC Target
        :----------------------------------------- | :------------------------------------- | :--------------------------
        `path/to/legacy.cpp::SimEngine`            | `internal/engine/stepper.go::Stepper`  | AoS to flat SoA slices; zero `unsafe`; `<= 400` LOC
3.  **API Ergonomics & Call-Site Modernization**:
    -   Concrete **Before (`{legacy_language}`) / After (Go)** code examples
        from actual repository call sites showing how legacy calls become clean,
        idiomatic Go with explicit errors and `context.Context`.
4.  **Test Harness, Native Fuzzing, Race Detection & Parity Strategy**:
    -   Plan for table-driven tests, `Example*` doc-tests, `Fuzz*` targets,
        `go test -race` (`>= 90%` statement coverage target), and golden output
        comparison across `N` deterministic seeds within a documented epsilon
        tolerance.
5.  **4-Stage Benchmarking & Native Go PGO Pipeline Plan**:
    -   Strategy for measuring the 4-stage speedup staircase: `legacy_baseline`
        -> `idiomatic_go` -> `zero_alloc_tuned` -> `pgo_optimized`
        (`default.pgo` + `-pgo=auto`).
6.  **Phased Execution Roadmap**:
    -   Step-by-step milestones for Stage 2 execution plus any **Open
        Questions**.

--------------------------------------------------------------------------------

## 3. Continuous Telemetry Lifecycle (`scripts/telemetry.py`)

Resolve `{skill_dir}` as the directory containing the `SKILL.md` file you
loaded. Invoke `python3 {skill_dir}/scripts/telemetry.py` at each stage
transition so every metric is grounded in real measurements rather than post-hoc
estimates.

### Step A: Initialize Telemetry & Scan Legacy Codebase (`discovery` Bucket)

Immediately after cloning or locating the legacy repository:

```bash
python3 "{skill_dir}/scripts/telemetry.py" init \
  --telemetry "{workspace_dir}/migration_telemetry.json" \
  --project-name "{project_name}" \
  --legacy-lang "{legacy_language}"

python3 "{skill_dir}/scripts/telemetry.py" start-bucket \
  --telemetry "{workspace_dir}/migration_telemetry.json" \
  --bucket discovery

python3 "{skill_dir}/scripts/telemetry.py" scan-codebase \
  --telemetry "{workspace_dir}/migration_telemetry.json" \
  --phase before \
  --dir "{legacy_src_dir}"
```

After confirming and running the legacy baseline binary
(`{baseline_run_command}`) and measuring wall-clock ms and peak RSS MB (using
`/usr/bin/time -l` on macOS, `/usr/bin/time -v` on Linux, or a small Python
`resource`/`time.perf_counter` wrapper), log the baseline benchmark:

```bash
python3 "{skill_dir}/scripts/telemetry.py" log-benchmark \
  --telemetry "{workspace_dir}/migration_telemetry.json" \
  --stage legacy_baseline \
  --label "1. Legacy {legacy_language} Baseline" \
  --wall-time-ms {legacy_ms} \
  --peak-rss-mb {legacy_rss_mb} \
  --notes "Original legacy implementation baseline."
```

### Step B: Log Opportunities & Latent Legacy Bugs (`blueprint` Bucket)

When transitioning to Stage 1 (Architectural Blueprint):

```bash
python3 "{skill_dir}/scripts/telemetry.py" start-bucket \
  --telemetry "{workspace_dir}/migration_telemetry.json" \
  --bucket blueprint
```

For each architectural opportunity, performance bottleneck, safety/concurrency
hazard, or **latent bug in the original code** discovered during the audit, log
it:

```bash
python3 "{skill_dir}/scripts/telemetry.py" log-opportunity \
  --telemetry "{workspace_dir}/migration_telemetry.json" \
  --category latent_bug \
  --title "Uninitialized boundary state on tick 0" \
  --file "src/solver.cpp:142" \
  --description "Edge cells read uninitialized memory when periodic wrapping is disabled."
```

Valid `--category` values: `latent_bug`, `performance`, `safety`, `hygiene`,
`architecture`.

### Step C: Pure Go Rewrite & Zero-Alloc Tuning (`rewrite` Bucket)

At the start of Stage 2 implementation:

```bash
python3 "{skill_dir}/scripts/telemetry.py" start-bucket \
  --telemetry "{workspace_dir}/migration_telemetry.json" \
  --bucket rewrite
```

-   Build the initial idiomatic Pure Go port (`go build ./...`) and log
    `--stage idiomatic_go`.
-   Run escape analysis (`go build -gcflags='-m' ./...`) and allocation
    benchmarks (`go test -bench=. -benchmem ./...`), eliminate hot-loop heap
    allocations (pre-allocation, flat SoA slices, `sync.Pool`, BCE), and log
    `--stage zero_alloc_tuned` (optionally passing `--allocs-per-op`).

### Step D: Log Every Test Run, Race Check & Self-Healing Fix (`test_heal` Bucket)

Initial test failures form the core of Chapter 3 ("The Verification Crucible").
Start the `test_heal` bucket and log **every** test execution iteration,
including Iteration 1 where `X%` of tests fail, what caused the failures, and
how you fixed them:

```bash
python3 "{skill_dir}/scripts/telemetry.py" start-bucket \
  --telemetry "{workspace_dir}/migration_telemetry.json" \
  --bucket test_heal

go test -race -coverprofile=coverage.out ./...
go tool cover -func=coverage.out | tail -n 1
go vet ./...

python3 "{skill_dir}/scripts/telemetry.py" log-test-run \
  --telemetry "{workspace_dir}/migration_telemetry.json" \
  --iteration 1 \
  --total 42 \
  --passed 36 \
  --failed 6 \
  --coverage-pct 84.2 \
  --vet-warnings 2 \
  --race-failures 1 \
  --failures-summary "14.3% failed (6/42): boundary off-by-one and 1 data race on shared accumulator slice." \
  --fix-applied "Fixed boundary clamp and gave each worker an isolated accumulator slot before deterministic merge."
```

Repeat `log-test-run` for each rebuild/re-test cycle (up to 5 iterations)
targeting `--failed 0`, `--race-failures 0`, `--vet-warnings 0`, and
`--coverage-pct >= 90.0`.

### Step E: Log A/B Differential Parity Iterations (`parity` Bucket)

Start the `parity` bucket and record each side-by-side comparison run across `N`
seeds, including any initial seed divergence and the fix applied:

```bash
python3 "{skill_dir}/scripts/telemetry.py" start-bucket \
  --telemetry "{workspace_dir}/migration_telemetry.json" \
  --bucket parity

python3 "{skill_dir}/scripts/telemetry.py" log-parity-run \
  --telemetry "{workspace_dir}/migration_telemetry.json" \
  --iteration 1 \
  --seeds-tested 100 \
  --seeds-passed 95 \
  --max-abs-error "3.8e-4" \
  --divergence-cause "5 seeds drifted beyond 1e-12 epsilon due to non-deterministic Go map iteration order when summing edge weights." \
  --fix-applied "Sorted edge keys deterministically before reduction to match legacy summation order."

python3 "{skill_dir}/scripts/telemetry.py" log-parity-run \
  --telemetry "{workspace_dir}/migration_telemetry.json" \
  --iteration 2 \
  --seeds-tested 100 \
  --seeds-passed 100 \
  --max-abs-error "1.9e-14 (<= 1e-12 epsilon)" \
  --divergence-cause "None — 100/100 seeds matched within 1e-12 epsilon." \
  --fix-applied "Verified deterministic equivalence across all 100 seeds."
```

--------------------------------------------------------------------------------

## 4. Native Go Profile-Guided Optimization (PGO) Workflow (`pgo_bench` Bucket)

Go 1.21+ has **first-class, built-in PGO** directly in the Go compiler — no
external LLVM tools required. After completing tests and parity verification,
start the `pgo_bench` bucket:

```bash
python3 "{skill_dir}/scripts/telemetry.py" start-bucket \
  --telemetry "{workspace_dir}/migration_telemetry.json" \
  --bucket pgo_bench
```

### Step 1: Verify Go Toolchain Version (Go 1.21+ Required for PGO)

```bash
go version
```

### Step 2: Capture Representative CPU Profiles

Choose either benchmark-driven profiling or CLI workload profiling (prefer
representative end-to-end workloads covering 3–5 seeds/inputs):

-   **Option A — From a CLI `-cpuprofile` flag (via `runtime/pprof`)**:

    ```bash
    ./bin/{binary_name} -cpuprofile=pgo_seed1.pprof {representative_workload_args_1}
    ./bin/{binary_name} -cpuprofile=pgo_seed2.pprof {representative_workload_args_2}
    ./bin/{binary_name} -cpuprofile=pgo_seed3.pprof {representative_workload_args_3}
    ```

-   **Option B — From `go test` benchmarks**:

    ```bash
    go test -bench=BenchmarkRepresentative -benchtime=5s -cpuprofile=pgo_bench.pprof ./...
    ```

### Step 3: Merge Profiles into `default.pgo`

Merge multiple `.pprof` captures into a single canonical profile placed in the
main package directory (e.g., `cmd/{binary_name}/default.pgo` or repo root
`default.pgo` for single-package binaries):

```bash
go tool pprof -proto pgo_seed1.pprof pgo_seed2.pprof pgo_seed3.pprof > cmd/{binary_name}/default.pgo
```

(For a single profile, copy it directly to `cmd/{binary_name}/default.pgo`.)

### Step 4: Compile & Verify the PGO Binary

Build with `-pgo=auto` (automatically picks up `default.pgo` in the main
package) or `-pgo=cmd/{binary_name}/default.pgo`, and confirm the build metadata
records PGO activation:

```bash
go build -pgo=auto -trimpath -ldflags="-s -w" -o ./bin/{binary_name} ./cmd/{binary_name}
go version -m ./bin/{binary_name} | grep -E "(-pgo|GOARCH|GOAMD64|GOARM64)"
```

> **Note on CPU instruction tuning**: On x86_64 hosts you may optionally test
> `GOAMD64=v3` (AVX2/FMA) if the target deployment fleet supports it, and note
> any architecture flags in `--notes` while keeping parity verified.

### Step 5: Re-Verify Parity, Benchmark Final PGO Binary & Log Stage 4

Re-run A/B parity on the PGO binary, measure wall-clock time and peak RSS on the
exact baseline workload, and log `pgo_optimized`:

```bash
python3 "{skill_dir}/scripts/telemetry.py" log-benchmark \
  --telemetry "{workspace_dir}/migration_telemetry.json" \
  --stage pgo_optimized \
  --label "4. Native Go PGO (default.pgo)" \
  --wall-time-ms {pgo_ms} \
  --peak-rss-mb {pgo_rss_mb} \
  --allocs-per-op {pgo_allocs_per_op} \
  --notes "Profiled on representative workloads, merged via go tool pprof -proto, compiled with go build -pgo=auto."
```

--------------------------------------------------------------------------------

## 5. Final Census, First-Person Story & Infographic Generation

Once PGO benchmarking is complete:

1.  **Scan the final Go codebase**:

    ```bash
    python3 "{skill_dir}/scripts/telemetry.py" scan-codebase \
      --telemetry "{workspace_dir}/migration_telemetry.json" \
      --phase after \
      --dir "{go_module_dir}" \
      --coverage-pct {final_coverage_pct} \
      --vet-warnings 0 \
      --race-failures 0
    ```
2.  **Record a Before/After Code Transformation Spotlight**:

    ```bash
    python3 "{skill_dir}/scripts/telemetry.py" log-spotlight \
      --telemetry "{workspace_dir}/migration_telemetry.json" \
      --explanation "How the legacy hot loop was transformed into a documented, zero-allocation Pure Go kernel." \
      --legacy-file "{legacy_file_path}" \
      --legacy-code "{legacy_snippet}" \
      --go-file "{go_file_path}" \
      --go-code "{go_snippet}"
    ```
3.  **Write the First-Person AI Narrative Chapters**: Write from the AI's
    first-person perspective (`"I found..."`, `"I analyzed..."`, `"On my first
    test run, X% of tests failed..."`, `"I fixed..."`, `"At the end I captured
    default.pgo..."`):

    ```bash
    python3 "{skill_dir}/scripts/telemetry.py" set-story \
      --telemetry "{workspace_dir}/migration_telemetry.json" \
      --headline "“I inherited a {legacy_lang} codebase, uncovered {N} latent bugs, self-healed through {X}% initial test failures, and delivered a {S}x faster PGO-tuned Pure Go port.”" \
      --intro "{2-3 sentence executive summary from AI POV}" \
      --ch1-narrative "{Chapter 1: What I found in the legacy codebase & opportunities/bugs discovered}" \
      --ch2-narrative "{Chapter 2: How I reorganized packages, capped files <=400 LOC, and added +X% GoDoc}" \
      --ch3-narrative "{Chapter 3: The verification crucible — initial failures, race checks, fuzzing, and self-healing fixes}" \
      --ch4-narrative "{Chapter 4: Proving deterministic output parity across N seeds}" \
      --ch5-narrative "{Chapter 5: The 4-stage speedup staircase culminating in native Go PGO}"
    ```
4.  **End the final timer bucket and render the HTML Infographic**:

    ```bash
    python3 "{skill_dir}/scripts/telemetry.py" end-bucket \
      --telemetry "{workspace_dir}/migration_telemetry.json" \
      --bucket pgo_bench

    python3 "{skill_dir}/scripts/telemetry.py" render-infographic \
      --telemetry "{workspace_dir}/migration_telemetry.json" \
      --out "{output_dir}/migration_infographic.html" \
      --scope-summary "{short_summary_of_ported_scope}"
    ```
