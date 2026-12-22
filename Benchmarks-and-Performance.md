# Benchmarks and Performance

Nevaarize prioritizes predictable semantics and low resource usage alongside throughput. Strict sequential IEEE-754 binary64 accumulation is the default in optimized JIT, no-opt JIT, and the reference evaluator. `NEVAARIZE_FLOAT_REASSOC=1` opts into loop reassociation for benchmark experiments only.

## Verified Benchmark Contract

`languagebench/bench_verified.nva` defines ten checksum-verified categories validated by `tests/performance/run_benchmark_tests.py`:

| Category | Checksum | Workload focus |
|:---|:---|:---|
| Integer Add | `12499997500000` | Counted 64-bit integer accumulation |
| Double Arith | `30000000.0` | Strict sequential IEEE-754 double accumulation |
| String Concat | `95000` | Generic string concatenation path |
| String Append | `100000` | Counted counted-loop append with variable right-hand side and in-place geometric growth |
| Array Push | `500000` | Repeated array growth and push |
| Struct Access | `399999980000000` | Repeated struct field reads and updates |
| Map Ops | `599997` | Map insertion, lookup, and mutation |
| Async Tasks | `50005000` | Async function creation, await, and result summation |
| Call Recursion | `338250` | Recursive function calls |
| GC Churn | `200000` | Allocation churn under collection |

The performance contract checks finite positive metrics, all ten checksums, throughput floors, peak RSS ceiling, strict-default and opt-in reassociation modes, and startup/compile latency and RSS probes.

```bash
./scripts/test.sh performance
./scripts/test.sh run languagebench/bench_verified.nva
```

## Language-Level Comparison Highlights

The following strict-default record was measured in an Ubuntu 26.04.1 LTS Docker sandbox on an Intel Core Ultra 5 115U with 15 GB RAM, with processes pinned to CPU 0 and warmed before timing. Results are indicative and vary by hardware.

| Category | Strict-Default Performance | Comparison in the same run |
|:---|:---|:---|
| Integer Add | 25,130M ops/sec | 3.9x over best reference (Rust) |
| Double Arith | 1,676M ops/sec | Strict sequential IEEE-754; 11,916M with opt-in reassociation |
| String Concat | 2,374M ops/sec | 1.7x over Zig |
| Array Push | 689M ops/sec | 2.0x over Zig |
| Struct Access | 103,168M ops/sec | 16.0x over Zig |
| Peak Memory Usage | 7.27 MB peak | Lowest overall in that run |

Reports:

- [Strict-default battle report](https://github.com/gtkrshnaaa/nevaarize/blob/main/languagebench/battle_report_strict.txt)
- [Opt-in reassociation report](https://github.com/gtkrshnaaa/nevaarize/blob/main/languagebench/battle_report.txt)
- [Benchmark sources](https://github.com/gtkrshnaaa/nevaarize/tree/main/languagebench)

Benchmark workloads live in `languagebench/bench_nevaarize.nva`, `languagebench/bench_verified.nva`, and polyglot reference programs for C, C++, Java, Go, Rust, Zig, Node.js, Python, PHP, and Lua. `scripts/setupBenchEnv.sh` and `languagebench/runComparison.sh` support comparative runs inside the sandbox.

## Backend and Harness Benchmarks

The following sections preserve the repository backend and headless harness benchmark record, including methodology, stdlib workloads, protocol roundtrip comparisons, JSON parse/stringify references, and comparative HTTP backend results.

Environment: Linux x86-64 Docker sandbox `nevaarize-test:latest`, 50 percent free host CPU and RAM cap, static release build with `-flto` (`-Oz` cold units, `-Os` hot runtime/stdlib units) and `-march=x86-64-v2 -mtune=generic`. Toolchains available inside the sandbox: Python 3, Node.js 18, Go 1.22, Rust 1.75.

All runs use the strict default IEEE-754 sequential float semantics. `NEVAARIZE_FLOAT_REASSOC` is not enabled for these benchmarks.

Language-level multi-runtime comparison reports:

- Strict sequential IEEE-754 default: [battle_report_strict.txt](https://github.com/gtkrshnaaa/nevaarize/blob/main/languagebench/battle_report_strict.txt)
- Opt-in `NEVAARIZE_FLOAT_REASSOC=1` reassociation: [battle_report.txt](https://github.com/gtkrshnaaa/nevaarize/blob/main/languagebench/battle_report.txt)

The strict-default report records Nevaarize at 25,130M Integer Add ops/sec, 1,676M Double Arith ops/sec, 2,374M String Concat ops/sec, 689M Array Push ops/sec, 103,168M Struct Access ops/sec, and 7.27 MB peak RSS. The opt-in reassociation report records 11,916M Double Arith ops/sec for the explicit benchmark mode while keeping strict sequential semantics as the default. Reproduce both reports inside the sandbox with `BENCH_REPORT_FILE` under `./scripts/test.sh shell`; run the short contract gate with `./scripts/test.sh performance`.

Reproduce the harness benchmarks inside the sandbox:

```bash
./scripts/test.sh harness-bench
```

Reproduce the comparative HTTP backend benchmark inside the sandbox:

```bash
./scripts/test.sh shell <<'EOF'
python3 tests/backend/run_http_benchmark.py --bin ./bin/nevaarize \
  --rounds 7 --warmup 500 --target-seconds 1.0 --hold-ms 150 \
  --implementations nevaarize,go,rust,node,python
EOF
```

## Nevaarize Stdlib Workloads

Measured by `tests/harness/run_benchmarks.py`:

| Workload | Measured |
|:---|:---|
| Buffer append 200,000 chunks | 4 ms, 200,000 bytes |
| String concat 4,000 appends | 1 ms, 8,000 bytes |
| Split 16,000 byte CSV line 100 times | 8 ms, 2,001 parts per split |
| Replace 200 times over 16,000 bytes | 6 ms, 16,000 bytes output |
| Strict JSON parse 1 KB 1,000 times | 1 ms |
| JSON deterministic stringify 1 KB 1,000 times | 1 ms |
| JSON tokenize 1 KB 500 times | 5 ms, 4,500 tokens total |
| Benchmark process peak RSS | 3,020 KB |

## Protocol Roundtrip: Request/Response Echo

300 sequential JSON-RPC style echo frames over stdin/stdout, same host and sandbox:

| Implementation | Elapsed | Messages/sec | Relative to Nevaarize |
|:---|:---|:---|:---|
| Rust 1.75 reference | 4.64 ms | 64,722 | 1.13x |
| Nevaarize reference harness | 5.25 ms | 57,196 | 1.00x |
| Go 1.22 reference | 6.68 ms | 44,918 | 0.79x |
| Python 3 reference | 15.96 ms | 18,796 | 0.33x |
| Node.js 18 reference | 251.51 ms | 1,193 | 0.02x |

Reference harness implementations live in `tests/harness/reference_echo.py`, `reference_echo.js`, `reference_echo.go`, and `reference_echo.rs`. Go and Node use their standard JSON libraries, Python uses `json`, and Rust uses a minimal standard-library parser specialized for the benchmark envelope because no external crates are installed in the sandbox. Nevaarize uses strict UTF-8 JSON parsing, deterministic sorted-key serialization, and a locked native frame writer.

## JSON Parse/Serialize Reference

1 KB payload, 1,000 iterations:

| Operation | Python reference | Nevaarize |
|:---|:---|:---|
| Parse | 1.95 ms | 1 ms |
| Stringify | 4.20 ms | 1 ms |

## Comparative HTTP Backend Benchmark

Fixture: `tests/backend/fixtures/httpBenchServer.nva` with a prebuilt static `/health` route and a dynamic JSON `/echo` route. Workload: 8 keep-alive client threads, 500 warmup requests, target 1 second of measured traffic per round, 7 rounds, rotating implementation order per round, and a fresh server process per implementation per round for deterministic RSS and CPU accounting.

Methodology:

- CPU microseconds per request are derived from the server process task set sampled immediately before the measured load and while connections remain held open after completion, so per-connection thread lifecycles are counted completely.
- Peak RSS is `VmHWM` sampled before server shutdown for each fresh round; the table reports the median round peak.
- The load generator uses persistent connections, parses response framing in place without per-request heap allocations, and uses blocking socket reads with `SO_RCVTIMEO` instead of a poll syscall per read.
- Throughput in a shared sandbox fluctuates with host scheduling; CPU per request and peak RSS are the stable cross-language comparisons in addition to median requests per second. The sandbox enforces a hard CPU quota derived from 50 percent of free host CPUs, so independent runs shift absolute RPS while preserving relative standing.

| Mode | Implementation | Median RPS | CPU (us/request) | Peak RSS (KB) |
|:---|:---|---:|---:|---:|
| `/health` | **Nevaarize** | 343,747 | **5.92** | **2,536** |
| `/health` | Go 1.22 | 193,567 | 17.55 | 14,508 |
| `/health` | Rust 1.75 | **346,885** | 6.49 | 2,620 |
| `/health` | Node.js 18 | 91,198 | 21.75 | 90,812 |
| `/health` | Python 3 | 163 | 140.00 | 19,536 |
| `/echo` | **Nevaarize** | **324,736** | **6.37** | 2,612 |
| `/echo` | Go 1.22 | 155,657 | 21.84 | 14,748 |
| `/echo` | Rust 1.75 | 303,875 | 8.39 | **2,600** |
| `/echo` | Node.js 18 | 45,001 | 42.77 | 81,600 |
| `/echo` | Python 3 | 188 | 150.00 | 19,664 |

Nevaarize ties the Rust reference on `/health` throughput (0.9 percent difference) and leads it on `/echo` throughput in this run. It leads all references on CPU per request in both modes, has the lowest `/health` peak RSS, and matches Rust within 12 KB (0.5 percent) on `/echo` peak RSS while beating Go, Node.js, and Python by large margins across every metric. Across repeated runs individual rounds cross over between Nevaarize and Rust on throughput; Nevaarize consistently stays at or below Rust on CPU per request and within memory noise on peak RSS.

## Architecture Changes Reflected Here

- HTTP keep-alive workers use a cgroup-aware worker count, a lock-free idle requeue fast path with one-lock handoff for queued connections, prebuilt static route wire responses, single-read stack-buffer request parsing without intermediate string copies, SSE header scanning with fast whitespace trimming, inline small request bodies, direct Linux socket syscalls on the request path, and raw thread-local response buffers.
- Release code links hot objects together with size-aware LTO (`-Oz` cold, `-Os` hot), keeping code and unwind metadata compact for lower peak RSS.
- Locale-bound C++ iostreams, filesystem paths, and printf/strtod formatting were replaced with compact stdio/POSIX helpers, a C-locale time formatter, and a fast exact decimal parser with a `strtod` fallback for edge ranges.
- GC workers use lazy payload lookup tables, 128-allocation arena collection thresholds, byte ownership bitmaps, and flagged free lists, reducing both RSS and collection pause overhead. OOM error paths format messages on the stack and reuse per-thread direct JSON array scratch so caught OOM longjmps do not leak C++ heap allocations.
- JIT HTTP response construction copies a prebuilt response map image, map literal templates use specialized size-class copies, and stack-bounds initialization is checked inline once per worker thread.
- Deterministic callgrind instruction totals for 2,000 echo requests on one worker dropped from 13.48M at checkpoint start to about 7.49M, and `/health` dropped from 5.29M to about 2.60M.

## Notes

- Buffer appends run in amortized linear time because capacity grows geometrically and output is built in native memory.
- String split and replace avoid prefix erasing and repeated full-string copies.
- JSON parser validates UTF-8, escape sequences, surrogate pairs, number grammar, and nesting depth; JSON stringify writes directly into a pre-reserved output buffer with sorted map keys.
- Harness roundtrip numbers include pipe syscall and Python client serialization overhead. The Nevaarize reference harness emits one locked frame write per response.
- Compiled Go and Rust reference binaries are built before timing so their numbers exclude compiler startup.

## Performance Architecture Reflected by These Results

- HTTP keep-alive workers use a cgroup-aware worker count, epoll-backed idle connection tracking keyed by descriptor, prebuilt static route responses, single-read stack-buffer request parsing, SSE header scanning, inline small request bodies, and raw thread-local response buffers.
- Release artifacts use `-flto` with `-Oz` for cold code and `-Os` for hot runtime and standard library units, keeping code pages and unwind metadata compact while preserving hot-path speed.
- Locale-bound iostreams, filesystem paths, and printf/strtod formatting are replaced with compact stdio/POSIX helpers, a C-locale time formatter, and a fast decimal parser with a `strtod` fallback.
- The GC uses adaptive young thresholds, lazy payload lookup tables, exact allocation sizes, byte accounting, and mmap return for large objects to keep RSS tied to live data.
- The JIT uses GPR induction pinning, XMM accumulator pinning, constant hoisting, packed float accumulators under opt-in reassociation, counted block loops, small-integer array packing, and specialized counted string append loops.
- Async task submission uses move-only thread pool callables and stores function pointers and small argument buffers inline in task records to reduce per-task heap allocation.

## Interpreting Benchmark Numbers

- Absolute throughput depends on host CPU quota, scheduling, frequency scaling, and thermal state. CPU time per request and peak RSS are more stable cross-machine comparisons than raw requests per second.
- Shared sandbox runs preserve relative standing more reliably than absolute numbers.
- `./scripts/test.sh performance` is the repeatable contract gate; the battle reports are historical records tied to the documented hardware and methodology.

## Related Pages

- [Testing and Verification](Testing-and-Verification)
- [Architecture Overview](Architecture-Overview)
- [JIT Compiler Architecture](JIT-Compiler-Architecture)
- [Backend Deployment](Backend-Deployment)
