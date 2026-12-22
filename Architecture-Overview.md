# Architecture Overview

Nevaarize is a self-contained language implementation with a shared frontend and four execution or verification paths: optimized JIT, no-opt JIT, C++26 reference evaluator, and the IR optimizer pipeline.

## Compiler and Runtime Components

| Component | Location | Responsibility |
|:---|:---|:---|
| Lexer and parser | `core/src/lexer.cpp`, `core/src/parser.cpp` | Tokenization, diagnostics, flattened AST construction, statement termination rules |
| Static validator | `core/src/grammar*.cpp` | Naming policy, duplicate declarations, unknown modules and methods, recursive local imports, semantic checks, performance hints |
| AST optimizer | `core/src/astOptimizer.cpp` | AST-level cleanup and normalization |
| IR pipeline | `core/src/irGenerator.cpp`, `core/src/optimizer.cpp` | AST to IRModule and optimizer path exercised by `--ir-opt` and differential tests |
| Reference evaluator | `core/src/evaluator.cpp` | Independent C++26 tree-walking semantics oracle |
| JIT compiler | `core/src/jit/` | x86-64 machine code emission, register allocation, loop fast paths, runtime helpers, bridge dispatch |
| Garbage collector | `core/include/gc.hpp` | Generational mark-sweep collector with precise roots, typing, budgets, and invariants |
| Native standard library | `core/stdlib/` | 18 C++26 modules including HTTP, JSON, crypto, AI, orchestrator, net, sync, and system |
| Embedded docs | `core/src/docs*.cpp` | Terminal manual topics, module summaries, search, aliases |
| Language server | `core/src/lsp*.cpp` | Framed JSON-RPC LSP with diagnostics, hover, completion |
| Product harness | `services/jobApi/service.nva` | Durable authenticated `/v1/jobs` service built with in-tree primitives |

## Frontend and Validation

```text
source -> lexer -> parser -> AST -> grammar validator
                              |
                              +-> AST optimizer -> IRModule -> optimizer
                              |
                              +-> reference evaluator
                              |
                              +-> JIT code generator -> executable memory
```

- Lexical rules reject underscores in identifiers, raw control characters in strings, malformed escapes, malformed numbers, and non-terminated statements with contextual diagnostics.
- The parser produces a flattened AST with source locations. `if`/`elif`/`while`/`for` conditions require parentheses.
- `-grammar` validates files and directories recursively without executing code, including local imports resolved relative to the importing file.
- The reference evaluator is an independent oracle used for differential and parity checks. It is not the production performance path.

## JIT Backend Highlights

- Direct code generation from AST nodes to Linux x86-64 instructions in `mmap` memory, switched to RX with `mprotect` before execution.
- Dual-word stack frames: 64-bit value word and 64-bit type tag word per slot, 16-byte aligned before calls.
- Linear-scan register allocation, GPR induction-variable pinning, XMM float accumulator pinning, constant hoisting, and counted-loop block emission.
- Specialized fast paths for integer and float arrays, compact small-integer arrays, struct field access, string append loops, map operations, recursion calls, and GC allocation points.
- Runtime helpers are entered through `JITExecutionGuard` to defer collection and convert hardware traps into language-level failures.
- Emitted code is verified before execution: code buffer patch bounds, prologue encoding, frame alignment, final return instruction, standalone function offsets, and unresolved patch checks.

See [JIT Compiler Architecture](JIT-Compiler-Architecture) for the detailed stack layout, register plan, loop optimizations, and trap recovery protocol.

## Garbage Collector Highlights

- Thread-local `GarbageCollector` per worker thread to avoid shared-heap lock contention.
- 16-byte object header encoding mark, arena, young, age, and exact payload size bits.
- Young and old generations with two-cycle age-based promotion; minor collections scan roots plus old containers and sweep young objects only.
- Precise JIT frame maps and safepoint register snapshots; collection never scans arbitrary native stack words.
- Deferred collection through `JITExecutionGuard` so runtime helpers can hold unrooted C++ locals safely.
- Configurable heap byte budget from `NEVAARIZE_MAX_MEMORY_BYTES` or the container cgroup limit, with catchable out-of-memory errors.
- Optional invariant verification through `NEVAARIZE_GC_VERIFY=1` in stress-GC builds.

See [Garbage Collector](Garbage-Collector) and [Runtime Contract](Runtime-Contract).

## Native Standard Library and Bridges

The standard library is implemented in C++26 under `core/stdlib/`, with matching runtime policy helpers, JIT bridge declarations, evaluator dispatch, and validator metadata. Modules include:

- Systems and services: `http`, `net`, `system`, `orchestrator`, `harness`, `io`, `sync`, `buffer`.
- Data and text: `json`, `csv`, `string`, `claw`.
- Compute and AI: `math`, `simd`, `ai`.
- Security and timing: `crypto`, `time`.
- Task helpers: `async`.

Every module is documented in the [Standard Library](Standard-Library) section of this wiki and in `docs/stdlib/` in the repository.

## Security-First Boundaries

- Capability masks gate filesystem, network, and environment access at runtime entry points.
- Child processes receive scrubbed environments, `PR_SET_NO_NEW_PRIVS`, disabled dumpability, `umask 077`, core dump disabled, closed extra descriptors, process groups, and bounded rlimits.
- HTTP parsing is bounded and rejects malformed framing; the outbound client rejects `https://` and leaves TLS termination to an audited reverse proxy.
- The strict dependency policy rejects external libraries, package manifests, vendored code, dynamic loading, and non-baseline architecture flags.
- Release artifacts are static and locally reproducible.

See [Security Model](Security-Model), [Dependency Policy](Dependency-Policy), and [Backend Deployment](Backend-Deployment).

## Repository Layout

```text
core/
  include/          C++26 headers, GC, runtime policy, JIT internals
  src/              lexer, parser, evaluator, IR, optimizer, docs, LSP
  src/jit/          code generator, runtime helpers, stdlib bridges
  stdlib/           native C++26 standard library modules
docs/               specifications, module references, internals, security
examples/           1,266 verified .nva example programs
languagebench/      benchmark suites and polyglot comparison reports
scripts/            test runner, dependency policy, installer, packaging
services/jobApi/    durable /v1/jobs product harness in Nevaarize
tests/              golden, negative, torture, differential, stability, invariants, fuzz, product
tasks/              local task log and current task pointer
```

## Related Pages

- [JIT Compiler Architecture](JIT-Compiler-Architecture)
- [Garbage Collector](Garbage-Collector)
- [Runtime Contract](Runtime-Contract)
- [Soundness and Stability](Soundness-and-Stability)
- [Testing and Verification](Testing-and-Verification)
