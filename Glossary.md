# Glossary

| Term | Meaning in Nevaarize |
|:---|:---|
| AST | Abstract syntax tree produced by the parser and consumed by the JIT, evaluator, AST optimizer, and IR pipeline. |
| AEAD | Authenticated encryption with associated data. Nevaarize provides RFC 8439 ChaCha20-Poly1305 through the `crypto` module. |
| Aging (GC) | Young survivor marking on the first minor collection before promotion to the old generation on the second minor collection. |
| Async handle | A runtime task handle with type tag `10`, returned by calling an `async function` and consumed by `await` or `async.free`. |
| Capability mask | Four monotonic bits gating filesystem read (`1`), filesystem write (`2`), network (`4`), and environment (`8`) access. |
| Counted loop | A canonical loop shape recognized by the JIT for register pinning, block unrolling, and specialized fast paths. |
| Differential testing | Seeded programs executed across optimized JIT, no-opt JIT, reference evaluator, and IR optimizer to detect semantic divergence. |
| Dual-word slot | A 16-byte JIT stack slot containing a 64-bit value word and a 64-bit type tag word. |
| Engine fault | A crash, signal termination, sanitizer finding, invariant violation, differential mismatch, or bounded-timeout failure classified as a stability failure. |
| Evaluator oracle | The independent C++26 tree-walking reference evaluator used for semantic parity and differential checks. |
| Executable memory | `mmap` pages switched from writable to RX with `mprotect` before executing generated x86-64 code. |
| Fault injection | Debug-only `NEVAARIZE_FAIL_ALLOC_AT` allocation failure sweep under ASan/LSan to validate OOM cleanup. |
| Forwarding pointer | Metadata used by stale array or map aliases after growth to locate the replacement storage. |
| Garbage collector (GC) | Thread-local generational mark-sweep collector with precise frame maps and register root snapshots. |
| IRModule / `--ir-opt` | Intermediate representation and optimizer pipeline selectable with `--ir-opt` and exercised by differential tests. |
| JIT | Just-in-time compiler emitting Linux x86-64 machine code directly from the AST at runtime. |
| `JITExecutionGuard` | RAII bridge guard that marks execution inside native helpers, defers GC, and prevents hardware traps from bypassing C++ destructors. |
| `--jit-no-opt` | JIT execution mode with specializations disabled, used as a conservative semantic baseline. |
| Longjmp boundary | Runtime error unwind from JIT to the language exception frame; requires no live heap-owning C++ locals at direct raise points. |
| Mock theater | Tests that mock the unit under test or assert tautologies. Forbidden by the repository verification policy. |
| Monotonic capabilities | Capability masks that can only be cleared at runtime. Dropped bits cannot be re-enabled without restarting the process. |
| `no_new_privs` | Linux prctl setting applied to child processes to prevent privilege escalation through exec. |
| Non-moving collector | Mark-sweep GC that never relocates live objects, keeping raw JIT pointers stable. |
| Old container | An old-generation reference-capable object scanned during minor collections to find old-to-young pointers. |
| Precise root map | Exact slot range and type information published by each JIT frame so collection inspects only live value slots. |
| Reference evaluator | Native C++26 AST evaluator used as a semantic oracle, not the production performance path. |
| Reverse proxy boundary | Deployment pattern where an audited proxy terminates TLS and forwards plain HTTP to a loopback or private Nevaarize listener. |
| Safepoint | Generated code location where register state is saved and GC may run with exact roots. |
| Static binary | Release binary linked statically against allowlisted system C/C++ runtime components with no external libraries. |
| Stress-GC | Build mode that forces frequent collections to expose missing roots and GC bookkeeping errors. |
| Strict dependency policy | Executable policy rejecting external libraries, package manifests, vendored code, dynamic loading, and non-baseline architecture flags. |
| `NEVAARIZE_FLOAT_REASSOC` | Explicit opt-in variable enabling floating-point loop reassociation for benchmark experiments. Default semantics remain strict sequential IEEE-754. |
| `--verify-jit` | CLI mode running optimized JIT, no-opt JIT, and reference evaluator in isolated children and comparing exit code and byte output. |
| x86-64-v2 | Baseline x86-64 microarchitecture level with SSE4.2, POPCNT, and CMPXCHG16B. AVX2 and AVX-512 are detected at runtime for SIMD helpers. |

## Related Pages

- [Project Overview](Project-Overview)
- [Language Reference](Language-Reference)
- [Runtime Contract](Runtime-Contract)
- [Security Model](Security-Model)
- [Testing and Verification](Testing-and-Verification)
