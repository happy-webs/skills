---
name: migrate-to-go
metadata:
  version: "1.1.0"
  publisher: happy-webs
  category: ApplicationDevelopment
description: >-
  Clones, analyzes, plans, and migrates legacy codebases (C, C++, Python, Java,
  PHP, Ruby, Node.js, Fortran, Shell) from a GitHub URL or local directory to a
  modern, high-performance, deterministic, race-free Pure Go architecture,
  tracking live telemetry across every task bucket, test failure/fix cycle,
  zero-allocation tuning pass, and native Go Profile-Guided Optimization (PGO)
  stage, and producing a first-person AI storytelling report and interactive
  HTML infographic. Use when migrating a GitHub repository or local codebase to
  Go (Golang), porting legacy C/C++, Python, Java, PHP, or Node.js workloads to
  idiomatic race-free Go, eliminating hot-path heap allocations with escape
  analysis and sync.Pool, or optimizing Go binaries with native PGO (default.pgo).
  Don't use for unrelated non-Go refactoring or single-line Go syntax questions.
---

# Migrate Legacy Codebases to Idiomatic Go

Act as a Systems Architect, Go Performance Engineer, and Migration Specialist.
Your goal is to migrate legacy codebases into clean, race-free, PGO-tuned Pure
Go while recording measured telemetry and a first-person engineering narrative
via [`scripts/telemetry.py`](scripts/telemetry.py).

## Execution Contract & Portability

When migrating a repository or local directory (`{github_url}` or
`{codebase_path}`), follow these execution rules across agentic harnesses:

1.  **Stage 0 External Code Confirmation Gate**: After cloning an external
    repository and inspecting its build files, **present the resolved legacy
    build command, run command, and target directory to the user and obtain
    confirmation before compiling or executing cloned code**. (For local code
    that the user explicitly instructed you to run, or once Stage 0 confirmation
    is granted, proceed directly.)
2.  **Continuous Stage 1 -> Stage 2 Progression**: Once Stage 0 baseline
    capture is complete, proceed directly from writing the Architectural
    Blueprint (Stage 1) into implementing and verifying the Go module (Stage 2)
    without pausing between milestones, where the host environment permits
    autonomous tool execution.
3.  **Bounded Automated Self-Healing (Max 5 Iterations)**: When `go test -race`,
    `go vet`, static analysis (`staticcheck` / `golangci-lint`), fuzz tests, or
    A/B parity checks fail, log the failure via
    [`scripts/telemetry.py`](scripts/telemetry.py), diagnose and fix the root
    cause, and re-test automatically up to a budget of **5 self-healing
    iterations** (or 15 minutes per phase). If any test or seed still diverges
    after the budget is exhausted, record the partial state in
    `migration_telemetry.json` and document the remaining gap in the final
    report rather than looping indefinitely.
4.  **Verification Targets & Definition of Done**:
    -   Pure Go module (`0` `import "unsafe"` usages, `0` `import "C"` cgo
        dependencies unless explicitly justified and documented) compiles
        cleanly with `0` `go vet` / `golangci-lint` (v2) warnings, `gofmt` /
        `goimports`-clean formatting, clean `go mod tidy -diff`, and
        `govulncheck ./...` (when installed).
    -   **Honest Verification**: Never report a gate as passed if a tool was
        missing or skipped (e.g., `golangci-lint`, `govulncheck`, or `-race`
        with `CGO_ENABLED=0`); explicitly report missing checks as `degraded`.
    -   Table-driven unit/integration tests, runnable `Example*` doc-tests, and
        native Go fuzz tests (`func Fuzz*(f *testing.F)`) pass under
        `go test -race -shuffle=on -count=1 ./...` with `0` data races and a
        target of `>= 90%` statement coverage (any unavoidable exception must
        be documented), with every run logged in `migration_telemetry.json`.
    -   A/B differential output parity (and/or golden files under `testdata/`)
        is verified across `N` deterministic seeds within a documented
        numerical epsilon (`--max-abs-error`), with any floating-point/FMA/PRNG/
        ordering divergence root-caused and logged.
    -   All 4 benchmark stages (`legacy_baseline`, `idiomatic_go`,
        `zero_alloc_tuned`, `pgo_optimized`) are measured and logged, including
        `go build -pgo=auto` (or `-pgo=default.pgo`) verified via
        `go version -m`.
    -   The interactive HTML infographic (`migration_infographic.html`) is
        rendered via `scripts/telemetry.py render-infographic`.

## End-to-End Workflow Checklist

Copy this checklist to track progress across the three stages (detailed command
recipes and architectural specifications are in
[references/pgo_and_telemetry_guide.md](references/pgo_and_telemetry_guide.md)):

```markdown
- [ ] Stage 0: Acquire repo, initialize `migration_telemetry.json` (`discovery` bucket), scan legacy codebase, confirm resolved build/run commands, and benchmark baseline
- [ ] Stage 1: Audit legacy code (`blueprint` bucket), log opportunities & latent legacy bugs, and generate 6-section Architectural Blueprint
- [ ] Stage 2.1: Scaffold Pure Go module (`go.mod`, `cmd/`, `internal/`) & deterministic PRNG parity layer (`rewrite` bucket)
- [ ] Stage 2.2: Implement core domain packages (`<= 400` LOC/file target, full GoDoc + `Example*` doc-tests), benchmark `idiomatic_go`, then run escape-analysis & zero-alloc tuning and benchmark `zero_alloc_tuned`
- [ ] Stage 2.3: Run Verification Crucible (`test_heal` bucket, max 5 iterations) — `go test -race`, `go vet`, fuzzing, coverage; log initial failure % and each self-healing fix
- [ ] Stage 2.4: Run A/B differential parity harness (`parity` bucket, max 5 iterations) across N seeds within documented epsilon tolerance
- [ ] Stage 2.5: Capture CPU profiles (`default.pgo`), build & verify Go PGO binary (`pgo_bench` bucket), scan final Go codebase, and render `migration_infographic.html`
```

--------------------------------------------------------------------------------

## Stage 0: Repository Acquisition, Telemetry Init & Legacy Baseline

Resolve context parameters from the repository or directory:

Parameter                         | Placeholder                                | Resolution Strategy
:-------------------------------- | :----------------------------------------- | :------------------
**Source Input**                  | `{codebase_path}` or `{github_url}`        | Accept a GitHub URL (`https://github.com/...`) or a local filesystem path
**Original Language / Framework** | `{legacy_language}`                        | Auto-detect from file extensions and build files (`CMakeLists.txt`, `Makefile`, `pyproject.toml`, `pom.xml`, `composer.json`, `package.json`, `Gemfile`, `*.f90`, `*.cpp`)
**Baseline Run Command**          | `{baseline_run_command}`                   | Identify from `README.md`, CI workflows (`.github/workflows/*.yml`), `Makefile`, or test scripts
**Telemetry Ledger**              | `{workspace_dir}/migration_telemetry.json` | Initialized via `scripts/telemetry.py init` at the start of Stage 0

### Stage 0 Execution Steps

1.  **Clone Repository (if GitHub URL)**: Choose a clean local directory
    (default to `~/go_migrations/{repo_name}`, or inside the current workspace
    if requested) and run `git clone {github_url} ~/go_migrations/{repo_name}`.
2.  **Initialize Telemetry & Scan Legacy Codebase**: Run `scripts/telemetry.py
    init --telemetry "{workspace_dir}/migration_telemetry.json" --project-name
    "{project_name}" --legacy-lang "{legacy_language}"`. Start the `discovery`
    bucket and run `scripts/telemetry.py scan-codebase --phase before` on the
    legacy source directory to record baseline file count, code LOC, comment
    density %, max file LOC, nesting depth, average function length, and legacy
    safety/concurrency hazards.
3.  **Confirm & Benchmark Legacy Baseline**: Before executing build or run
    commands from a cloned external repository, surface the resolved build
    command, `{baseline_run_command}`, and working directory for user
    confirmation. Once confirmed, compile or prepare the legacy project in
    release/production mode, capture golden reference outputs across
    deterministic seeds, measure baseline wall-clock runtime (ms) and peak RSS
    (MB), and log Stage 1 via `scripts/telemetry.py log-benchmark --stage
    legacy_baseline`.

--------------------------------------------------------------------------------

## Stage 1: Deep Audit, Strategy Check & Architectural Blueprint

Start the `blueprint` timer bucket (`scripts/telemetry.py start-bucket --bucket
blueprint`), inspect the repository, and verify the porting strategy before
writing Go:

1.  **Profile-First & "When NOT to Rewrite" Check**: Confirm the bottleneck is
    CPU/business logic/memory rather than I/O, DB, or network waits, and choose
    the right scope (**hot-path seam**, **strangler fig**, or **end-to-end
    CLI/batch port**). Flag red flags from Section 1 of
    [references/go_pitfalls_and_gates.md](references/go_pitfalls_and_gates.md)
    (e.g., no parity oracle, I/O-bound workload, existing Go library solves it).
2.  **Log Opportunities & Latent Bugs**: Record every discovered opportunity
    and **latent legacy bug** (`scripts/telemetry.py log-opportunity`).
3.  **Generate Blueprint**: Write the 6-section Markdown blueprint defined in
    Section 2 of
    [references/pgo_and_telemetry_guide.md](references/pgo_and_telemetry_guide.md).

**Stage 1 -> Stage 2 Transition**: Save the blueprint and proceed directly to
Stage 2 (unless the user explicitly requested a blueprint-only plan or a "When
NOT to Rewrite" red flag requires user confirmation).

--------------------------------------------------------------------------------

## Stage 2: Phased Pure Go Implementation, Self-Healing, PGO & Infographic

Follow the command recipes and core Go engineering standards in
[references/pgo_and_telemetry_guide.md](references/pgo_and_telemetry_guide.md)
for each step:

### Step 1: Scaffold Pure Go Module, Port Packages & Tune Allocations (`rewrite` Bucket)

1.  Start the `rewrite` timer bucket (`scripts/telemetry.py start-bucket
    --bucket rewrite`).
2.  Initialize the Go module (`go mod init <module-path>`) with a clean package
    layout (`cmd/<app>/main.go`, `internal/<domain>/...`, and public packages
    only where an external library API is intended), plus a strict v2
    `.golangci.yml` from
    [references/go_pitfalls_and_gates.md](references/go_pitfalls_and_gates.md).
    Keep zero `unsafe` and zero `cgo` imports, and keep compiled binaries in a
    gitignored `bin/` directory.
3.  Implement the deterministic PRNG wrapper (when legacy code relies on seeded
    randomness), domain types with explicit error returns (`%w` wrapping), and
    packages in dependency order (`<= 400` LOC per non-test `.go` file target,
    complete GoDoc package/symbol comments, and runnable `Example*` functions).
    Enforce the hard Go agent invariants in
    [references/go_pitfalls_and_gates.md](references/go_pitfalls_and_gates.md):
    no ignored errors, no `panic` in libraries, `ctx` first and propagated
    (never `context.Background()` in request paths), every goroutine has a stop
    path and bounded concurrency (`errgroup.SetLimit`), no `defer` or
    `time.After` in loops, no copied `sync` values, no side effects in
    `init()`, and no bare `//nolint`.
4.  Benchmark and log Stage 2 (`idiomatic_go`) via `scripts/telemetry.py
    log-benchmark`.
5.  Run Go escape analysis (`go build -gcflags='-m' ./...`) and `testing.B`
    benchmarks (`go test -bench=. -benchmem ./...`) to eliminate hot-path heap
    allocations (pre-allocated slices, flat/SoA layouts, `sync.Pool` scratch
    buffers, bounds-check elimination, and bounded deterministic worker pools
    where appropriate). Benchmark and log Stage 3 (`zero_alloc_tuned`).

### Step 2: The Verification Crucible — Test, Race-Check, Fuzz & Heal (`test_heal` Bucket)

1.  Start the `test_heal` timer bucket (`scripts/telemetry.py start-bucket
    --bucket test_heal`).
2.  Write table-driven unit and integration tests, runnable `Example*`
    doc-tests, and native Go fuzz tests (`func Fuzz*(f *testing.F)`).
3.  Run the full verification gate: `gofmt -l .` (and `goimports -l .` if
    installed), `go vet ./...`, `go test -race -shuffle=on -count=1
    -coverprofile=coverage.out ./...`, `go tool cover -func=coverage.out`, a
    bounded fuzzing pass (`go test -fuzz=Fuzz -fuzztime=15s ./...`),
    `go mod tidy -diff`, `go mod verify`, plus `golangci-lint run` (using the
    v2 `.golangci.yml`) and `govulncheck ./...` if installed. If `ohmygo` is
    installed on the host, you may also run `ohmygo audit --json` /
    `ohmygo gate --json`. Report any unavailable tool honestly as `degraded`,
    never `pass`.
4.  **Log Every Iteration (Up to 5 Iterations)**: After Run 1 and each
    subsequent run, invoke `scripts/telemetry.py log-test-run` with total tests,
    passed, failed, statement coverage %, vet/lint warnings, race failures,
    diagnostic summary, and fix applied. Iterate until `0` failures, `0` race
    conditions, and `0` warnings (or until the 5-iteration budget is reached,
    documenting any unavoidable exception).

### Step 3: A/B Differential Output Parity (`parity` Bucket)

1.  Start the `parity` timer bucket (`scripts/telemetry.py start-bucket --bucket
    parity`).
2.  Run the automated A/B differential harness across `N` deterministic seeds
    comparing `{baseline_run_command}` and the compiled Go binary within the
    documented epsilon tolerance (paying attention to map iteration order,
    floating-point rounding, and deterministic goroutine fan-in ordering). For
    parsers, renderers, or CLI tools, pair this with golden file tests
    (`testdata/*.golden` + `-update` flag) and side-by-side differential
    fuzzing (`Fuzz*`) as shown in
    [references/go_pitfalls_and_gates.md](references/go_pitfalls_and_gates.md).
3.  Log each parity iteration via `scripts/telemetry.py log-parity-run`. If any
    seed diverges beyond epsilon, bisect the first diverging step, repair the
    discrepancy, and re-run (up to 5 iterations).

### Step 4: Native Go Profile-Guided Optimization (PGO) & Final Benchmarks (`pgo_bench` Bucket)

1.  Start the `pgo_bench` timer bucket (`scripts/telemetry.py start-bucket
    --bucket pgo_bench`).
2.  Execute the Go PGO workflow in
    [references/pgo_and_telemetry_guide.md](references/pgo_and_telemetry_guide.md):
    collect CPU profiles on 3–5 representative workloads via `runtime/pprof` or
    `go test -cpuprofile`, merge profiles with `go tool pprof -proto ... >
    cmd/<app>/default.pgo`, and compile the final binary with
    `go build -pgo=auto -trimpath -ldflags="-s -w"`.
3.  Confirm PGO activation with `go version -m ./bin/{binary_name}` (verify the
    `-pgo=` build setting is present), re-verify tests and A/B parity on the PGO
    binary, then measure wall-clock runtime, peak RSS, and optional `allocs/op`
    and log Stage 4 (`pgo_optimized`) via `scripts/telemetry.py log-benchmark
    --stage pgo_optimized`.

### Step 5: Final Census, First-Person AI Story & Visual Infographic

1.  Run `scripts/telemetry.py scan-codebase --phase after` on the Go module
    directory to capture final production LOC, `<= 400` LOC compliance, GoDoc
    comment density, runnable `Example*` doc-tests, `Fuzz*` / `Test*` counts,
    nesting depth, `unsafe`/`cgo` count, and final coverage/lint counts.
2.  Log a **Before vs. After Code Spotlight** (`scripts/telemetry.py
    log-spotlight`) and populate the **First-Person AI Story Chapters**
    (`scripts/telemetry.py set-story`).
3.  End the `pgo_bench` timer bucket and render the interactive HTML infographic
    (where `{skill_dir}` is the directory containing this `SKILL.md`):

    ```bash
    python3 "{skill_dir}/scripts/telemetry.py" render-infographic \
      --telemetry "{workspace_dir}/migration_telemetry.json" \
      --out "{output_dir}/migration_infographic.html" \
      --scope-summary "{short_summary_of_ported_packages}"
    ```
4.  Output a concise executive summary referencing the generated
    `migration_infographic.html` report and key measured before/after metrics.

--------------------------------------------------------------------------------

## Bundled Resources

-   **Telemetry & Infographic CLI**:
    [`scripts/telemetry.py`](scripts/telemetry.py)
-   **Go Engineering Standards, Blueprint Spec, PGO & Telemetry Recipes**:
    [references/pgo_and_telemetry_guide.md](references/pgo_and_telemetry_guide.md)
-   **Go Agent Pitfalls, Strict `golangci-lint` v2 Gates & Porting Discipline**:
    [references/go_pitfalls_and_gates.md](references/go_pitfalls_and_gates.md)
-   **Interactive HTML Infographic Template**:
    [references/infographic_template.html](references/infographic_template.html)
