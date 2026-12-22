# Testing and Verification

Nevaarize treats verification as an executable engineering contract rather than a collection of happy-path tests. The repository combines multi-mode semantic parity, differential execution, sanitizers, stress collection, allocation fault injection, fuzzing, invariants, an executable soundness model, and full-corpus execution.

## Sandbox Rule

All builds, tests, fuzzers, sanitizers, benchmarks, and packaging validation run inside the resource-capped Docker sandbox through `./scripts/test.sh`:

- The runner samples current host free CPU and RAM and caps each container at 50 percent of currently free capacity.
- A swap limit equal to the memory limit prevents swap thrash.
- The runner refuses to start below configured CPU and memory safety floors.
- The host root toolchain and system installation remain untouched.
- Containers are task-scoped and removed after each command.

## Verification Commands

| Command | Purpose |
|:---|:---|
| `./scripts/test.sh build` | Dependency guard, release build, and binary linkage audit. |
| `./scripts/test.sh run [args]` | Run a script or fixture command inside the sandbox. |
| `./scripts/test.sh all` | Core suites, docs, installer, validator, orchestrator, backlog. |
| `./scripts/test.sh docs` | Terminal docs CLI regression suite. |
| `./scripts/test.sh hygiene` | English-only prose, no em dash, and no emoji checks. |
| `./scripts/test.sh installer` | Curl installer archive build and install tests. |
| `./scripts/test.sh backlog` | Reconciled 245-case algorithm backlog audit. |
| `./scripts/test.sh sandbox` | Monotonic capability and process sandbox contract. |
| `./scripts/test.sh stdlib` | Sync, crypto, JSON property, and durable IO expansion suite. |
| `./scripts/test.sh performance` | Strict-default and opt-in benchmark contract suite. |
| `./scripts/test.sh packaging` | Deterministic release archive, checksum, and extraction gate. |
| `./scripts/test.sh lsp` | Language Server Protocol diagnostics, hover, completion gate. |
| `./scripts/test.sh product` | Durable `/v1/jobs` product API end-to-end suite. |
| `./scripts/test.sh validator` | Lexer, parser, and grammar fixtures. |
| `./scripts/test.sh orchestrator` | Process supervision and policy gate. |
| `./scripts/test.sh stability` | Clustered engine stability proof. |
| `./scripts/test.sh adequacy` | Computational adequacy score. |
| `./scripts/test.sh backend` | HTTP and backend hardening gate. |
| `./scripts/test.sh invariants` | GC, codegen, bridge, handle, and model audits. |
| `./scripts/test.sh examples-stress` | Full example corpus under stress-GC. |
| `./scripts/test.sh examples-valgrind` | Full example corpus under Valgrind memcheck. |
| `./scripts/test.sh harness` | Headless JSON harness protocol and worker isolation tests. |
| `./scripts/test.sh harness-bench` | Stdlib and harness protocol benchmark suite. |
| `./scripts/test.sh diff [count] [seed]` | Seeded cross-engine differential testing. |
| `./scripts/test.sh fuzz [runs]` | Frontend, JIT, and JSON fuzz targets under ASan. |
| `./scripts/test.sh tsan` | ThreadSanitizer concurrency gate. |
| `./scripts/test.sh verify` | Full multi-layer verification pipeline. |
| `./scripts/test.sh shell` | Interactive shell inside the sandbox. |

Run `--verify-jit` for a direct three-mode check:

```bash
./scripts/test.sh run --verify-jit tests/golden/01_arithmetic_and_promotion.nva
```

## Gate Matrix

| Gate | What it proves |
|:---|:---|
| Strict dependency policy | Source includes, headers, manifests, Makefile flags, and static binary linkage stay within the C++26 stdlib and allowlisted Linux/POSIX surface. |
| Golden, negative, torture | Deterministic semantics, error diagnostics, recursion, numeric boundaries, scoping, register pressure, string append parity, and async behavior across release, stress-GC, ASan/LSan, and UBSan builds. |
| Differential testing | 10,000 seeded programs agree across optimized JIT, no-opt JIT, reference evaluator, and IR optimizer path. |
| Static validator | Valid and invalid fixtures cover lexical, syntax, naming, semantic, import, and module metadata rules. |
| Engine stability clusters | 134 checks across semantic parity, user-error isolation, resource contract, stress/sanitizers, fail-closed hardening, allocation fault injection, grammar matrix, bounded soak, differential parity, and backend regression. |
| Computational adequacy | 100/100 across semantics, differential oracle, resource policy, universality witnesses (Rule 110 and Brainfuck), HTTP hardening, dependency policy, and regression/portability. |
| Backend hardening | 32 checks for HTTP headers, query decoding, response envelopes, parser rejection, limits, deadlines, overload `503`, graceful shutdown, logs, metrics, chunked paths, keep-alive reuse, stale connection recovery, and strict client framing. |
| Standard library expansion | 10 checks for read-write locks, wait groups, ChaCha20-Poly1305 vectors and tamper rejection, SHA-512/HMAC/PBKDF2/HKDF/base64url, JSON Pointer, Merge Patch, ISO-8601, atomic durable writes, and capability-denied writes. |
| JSON property conformance | Independent Python oracles over 136 pointer cases and 75 merge-patch cases across optimized JIT, no-opt JIT, and evaluator modes. |
| Performance benchmark contract | Ten checksum-verified categories with throughput floors, peak RSS ceiling, strict-default and opt-in reassociation modes, and startup/compile latency probes. |
| Release packaging | Deterministic archive layout, manifest metadata, checksum verification, extracted binary smoke and docs behavior, and byte-identical rebuilds. |
| Language Server Protocol | Initialize capabilities, diagnostics, incremental change clearing, local import resolution, module hover, alias completion, unknown-method errors, and clean shutdown. |
| Product harness | 33 end-to-end checks against the real `/v1/jobs` service including auth, validation, durable recovery, overload, cancellation, idempotency, worker isolation, metrics, and graceful shutdown. |
| Orchestrator and sandbox | Process supervision, timeout cancellation, bounded output, capability masks, environment scrubbing, `no_new_privs`, rlimits, descriptor closure, and evaluator/JIT parity. |
| Invariants and soundness | GC invariants, codegen invariants, bridge error-path audit, runtime handle audit, and executable soundness model exploration. |
| Concurrency and memory | TSan async/sync/HTTP/resolver checks, ASan/LSan, UBSan, Valgrind, bounded memory soak, and failure injection. |
| Fuzzing | Seeded frontend, JIT, and JSON fuzz targets under ASan. |
| Example corpus | 1,266 examples under release, stress-GC, ASan/LSan, and UBSan, plus Valgrind and deterministic example gates. |

## Engine Stability Definition

The stability contract classifies these outcomes as engine faults and fails immediately:

- Process termination by signal or shell-style signal exit code 128 or higher.
- Panic or trap output such as core panic, fatal runtime error, fatal hardware trap, segmentation fault, bus error, illegal instruction, or `terminate called`.
- Sanitizer findings from AddressSanitizer, LeakSanitizer, UndefinedBehaviorSanitizer, or ThreadSanitizer.
- GC invariant violations, JIT verifier failures, or differential mismatch across execution modes.
- Timeout while executing a valid fixture or bounded resource check.

Expected outcomes for valid programs are success, user error with a clean diagnostic, or resource failure with a catchable or documented policy result. Resource exhaustion must never produce a crash, leak, sanitizer report, or invariant violation.

## Verification Scope and Limits

The verification baseline is empirical evidence plus bounded state-machine model checking, mechanical source audits, differential checking, sanitizers, fuzzing, and stress execution. It is not a mechanized formal proof against every compiler or runtime defect, kernel bug, or hardware fault. The supported contract is Linux x86-64-v2 with the static release binary within configured policy limits.

The canonical status document is [Testing and Hardening Plan](https://github.com/gtkrshnaaa/nevaarize/blob/main/docs/internals/testing-and-hardening-plan.md). See also [Soundness and Stability](Soundness-and-Stability) and [Runtime Contract](Runtime-Contract).

## Related Pages

- [Soundness and Stability](Soundness-and-Stability)
- [Runtime Contract](Runtime-Contract)
- [Security Model](Security-Model)
- [Benchmarks and Performance](Benchmarks-and-Performance)
- [Contributing and Development Workflow](Contributing-and-Development-Workflow)
