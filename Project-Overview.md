# Project Overview

Nevaarize is a native Linux x86-64 programming language and service runtime implemented in pure C++26 with zero external dependencies. It compiles source directly from an AST to executable machine code at runtime and ships with a native standard library, async task runtime, garbage collector, static validator, terminal documentation, and Language Server Protocol server.

## Design Goals

- **Native performance without external compilers or runtimes**: direct AST-to-x86-64 code generation, no LLVM, no bytecode interpreter on the production path, and no package ecosystem.
- **Predictable semantics**: strict sequential IEEE-754 binary64 accumulation by default across optimized JIT, no-opt JIT, and reference evaluator; reassociation only through the explicit `NEVAARIZE_FLOAT_REASSOC=1` opt-in.
- **Resource-bounded failure containment**: memory budgets, call depth, parse depth, handle caps, JSON/HTTP limits, worker rlimits, and catchable out-of-memory errors.
- **Monotonic security controls**: capability bits gate filesystem, network, and environment operations; runtime reduction can only clear bits.
- **Verification-first engineering**: optimized JIT, no-opt JIT, evaluator oracle, and IR optimizer are cross-checked on deterministic suites and seeded differential programs.
- **Self-contained tooling**: built-in terminal documentation, static validator, LSP server, deterministic local release packaging, and a dependency-free test sandbox.

## Feature Matrix

| Area | Capabilities |
|:---|:---|
| Execution engine | Direct x86-64 JIT, no-opt JIT baseline, C++26 reference evaluator oracle, AST to IRModule to Optimizer path, `--verify-jit` parity report |
| Language | Dynamic type tags, 64-bit integers, IEEE-754 doubles, binary-safe strings, arrays, typed-key maps, structs, functions, exceptions, local and standard library imports |
| Concurrency | `async function`, task handles, `await`, pooled worker threads, cycle-safe cross-thread cloning, exception propagation, `async` and `sync` modules |
| Memory management | Generational mark-sweep GC, precise JIT frame root maps, safepoint register snapshots, typed container tracing, age-based promotion, configurable heap budget |
| Standard library | `ai`, `async`, `buffer`, `claw`, `crypto`, `csv`, `harness`, `http`, `io`, `json`, `math`, `net`, `orchestrator`, `simd`, `string`, `sync`, `system`, `time` |
| Service runtime | Bounded HTTP/1.1 server and keep-alive client, durable job store, orchestrator process supervision, structured JSON logs, Prometheus metrics |
| Security | Monotonic capability masks, scrubbed child environments, `PR_SET_NO_NEW_PRIVS`, rlimits, process-group cancellation, constant-time crypto helpers |
| Developer tooling | `-grammar` static validator, interactive REPL, terminal manual, LSP server, deterministic packaging, Docker sandbox test runner |
| Platform | Linux x86-64-v2 baseline, static release binary, runtime AVX2/AVX-512 dispatch for SIMD workloads |

## Execution Pipeline

```text
Source Code (.nva)
       |
       v
   [Lexer] -----> tokens and lexical diagnostics
       |
       v
   [Parser] ----> flattened AST and syntax diagnostics
       |
       +-----> -grammar static validator (naming, semantics, imports, performance hints)
       |
       +-----> --ir-opt AST -> IRModule -> Optimizer pipeline
       |
       +-----> --eval-oracle native C++26 reference evaluator
       |
       v
   [JIT] -------> Linux x86-64 machine code in executable memory -> execute
```

The static validator, reference evaluator, IR optimizer path, and JIT compiler share the same frontend and standard library metadata. This makes multi-mode parity checks practical and keeps diagnostics consistent.

## Runtime Architecture at a Glance

- **Frontend**: lexer, parser, AST optimizer, grammar checker, and docs metadata.
- **JIT backend**: expression and statement compilers, register allocator, loop fast paths, code buffer verifier, executable memory manager, and runtime helpers in `core/src/jit/`.
- **Garbage collector**: header-only generational mark-sweep collector in `core/include/gc.hpp`.
- **Native standard library**: 18 modules implemented in C++26 under `core/stdlib/`, with JIT bridges and evaluator dispatch.
- **Reference services**: a durable `/v1/jobs` product harness in `services/jobApi/service.nva`, a headless JSON harness, HTTP backend fixtures, and orchestrator supervision.

See [Architecture Overview](Architecture-Overview), [JIT Compiler Architecture](JIT-Compiler-Architecture), and [Garbage Collector](Garbage-Collector) for details.

## Language at a Glance

```nva
import stdlib math as m
import stdlib time as t

struct Task {
    name,
    priority
}

function score(task) {
    return task.priority * m.Abs(task.priority)
}

async function processTask(task) {
    return task.name + ":" + str(score(task))
}

tasks = [Task("Deploy", 5), Task("Docs", 2), Task("Review", 4)]
start = t.nanos()

for (task in tasks) {
    if (task.priority >= 3) {
        print(task.name, score(task))
    }
}

result = await processTask(tasks[0])
elapsedNs = t.nanos() - start
print("result:", result, "elapsedNs:", elapsedNs)
```

Key language rules:

- Identifiers use ASCII letters and digits and cannot contain underscores. Use camelCase for variables, functions, parameters, fields, and aliases; PascalCase for structs.
- Conditions require parentheses. Statements end at newline, semicolon, or closing brace.
- Functions are declared with `function`; `async function` returns a task handle consumed by `await`.
- Control flow supports `if`/`elif`/`else`, `while`, `for (item in iterable)`, `break`, `continue`, `try`/`catch`/`finally`, and `throw`.
- Imports use `import stdlib <module> as <alias>` or `import "path.nva" as <alias>`. Local paths resolve relative to the importing file.
- There is no source literal for nil. Runtime APIs produce nil with type tag `3`.

Read the full [Language Reference](Language-Reference) and [Syntax and Grammar](Syntax-and-Grammar).

## Platform and Build Requirements

- Operating system: Linux x86-64 with x86-64-v2 support (SSE4.2, POPCNT, CMPXCHG16B).
- Compiler: Clang 18 or newer (preferred) or GCC 14 or newer with `-std=c++26` support.
- Build tooling: GNU Make, Python 3 for the dependency policy guard and test runners, and Docker for the sandbox verification workflow.
- Runtime dependencies: none. The release binary is static and links only allowlisted system C/C++ runtime components.

## Verification and Performance Summary

- Checked-in verification baseline covers static policy, sanitizers, differential execution, fuzzing, Valgrind, TSan, invariants, and the full example corpus.
- `languagebench/bench_verified.nva` defines ten checksum-verified categories: Integer Add, Double Arith, String Concat, String Append, Array Push, Struct Access, Map Ops, Async Tasks, Call Recursion, and GC Churn.
- `./scripts/test.sh verify` runs the full multi-layer verification pipeline inside the resource-capped Docker sandbox.
- See [Testing and Verification](Testing-and-Verification) and [Benchmarks and Performance](Benchmarks-and-Performance) for commands and interpretation.

## Project Facts

| Item | Value |
|:---|:---|
| Version | Nevaarize v0.2.3 |
| Implementation | C++26 standard library plus allowlisted Linux/POSIX headers |
| Target | Linux x86-64-v2 and newer, static release binary |
| External dependencies | None |
| Standard library | 18 native modules |
| Example corpus | 1,266 verified `.nva` programs |
| License | MIT License |
| Repository | [github.com/gtkrshnaaa/nevaarize](https://github.com/gtkrshnaaa/nevaarize) |
| Documentation site | [gtkrshnaaa.github.io/nevaarize](https://gtkrshnaaa.github.io/nevaarize) |

## Next Steps

- Install or build the project with [Installation](Installation) and run your first program with [Getting Started](Getting-Started).
- Browse the [Standard Library](Standard-Library) and pick a module reference such as [json](Standard-Library-json), [http](Standard-Library-http), [crypto](Standard-Library-crypto), or [orchestrator](Standard-Library-orchestrator).
- Review the [Security Model](Security-Model) before deploying a service.
- Read [Testing and Verification](Testing-and-Verification) to reproduce the verification gates locally.
