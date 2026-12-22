# Nevaarize Wiki

Nevaarize is a high-performance programming language with a native JIT compiler that generates Linux x86-64 machine code at runtime. It combines async/await concurrency, a generational mark-sweep garbage collector with precise root maps and configurable resource budgets, a native 18-module standard library, strict static validation, and zero external dependencies, all implemented in C++26.

This wiki is the organized documentation hub for the [Nevaarize repository](https://github.com/gtkrshnaaa/nevaarize). It covers installation, language semantics, every standard library module, the JIT compiler and garbage collector, security boundaries, verification, benchmarks, deployment, and contribution rules.

## Quick Navigation

| Area | Start here | What you will find |
|:---|:---|:---|
| Start | [Project Overview](Project-Overview) | Design goals, architecture summary, feature matrix, project facts |
| Start | [Installation](Installation) | One-line installer, build requirements, PATH, updates, uninstall, troubleshooting |
| Start | [Getting Started](Getting-Started) | First program, REPL, variables, functions, control flow, imports, validation |
| Start | [CLI Reference](CLI-Reference) | Every option, exit code, diagnostic format, docs command, LSP command |
| Language | [Language Reference](Language-Reference) | Complete observable language guide with examples |
| Language | [Syntax and Grammar](Syntax-and-Grammar) | Lexical conventions, operator precedence, statements, declarations, imports |
| Language | [Type System and Memory Model](Type-System-and-Memory-Model) | Runtime tags, heap layouts, register and stack allocation |
| Language | [Async and Concurrency](Async-and-Concurrency) | Async functions, task handles, worker isolation, exceptions, stack bounds |
| Library | [Standard Library](Standard-Library) | 18 native modules, built-ins, map key rules, capability and resource policy |
| Library | [Environment and Resource Limits](Environment-and-Resource-Limits) | Complete NEVAARIZE_* environment variable reference |
| Internals | [Architecture Overview](Architecture-Overview) | Compiler pipeline, repository layout, runtime components, design principles |
| Internals | [JIT Compiler Architecture](JIT-Compiler-Architecture) | x86-64 code generation, dual-word frames, loop fast paths, trap recovery |
| Internals | [Garbage Collector](Garbage-Collector) | Generational mark-sweep design, age-based promotion, precise roots, budgets |
| Internals | [Runtime Contract](Runtime-Contract) | Frozen observable semantics across optimized JIT, no-opt JIT, and evaluator |
| Security | [Security Model](Security-Model) | Trust boundaries, capability bits, process sandbox, crypto scope, deployment checklist |
| Security | [Security Policy](Security-Policy) | Vulnerability reporting, supported versions, coordinated disclosure |
| Quality | [Testing and Verification](Testing-and-Verification) | Sandbox gate matrix, sanitizers, differential testing, invariants, stability clusters |
| Quality | [Benchmarks and Performance](Benchmarks-and-Performance) | Verified benchmark categories, strict IEEE-754 policy, comparative results |
| Community | [Contributing and Development Workflow](Contributing-and-Development-Workflow) | Repository layout, task workflow, coding standards, module checklist |
| Community | [Code of Conduct](Code-of-Conduct) | Community expectations and the current solo-maintainer contribution policy |

## What Is Nevaarize

Nevaarize is a dynamically typed, type-tagged programming language designed for high-performance numerical computing, asynchronous workflows, backend services, and native system integration without external libraries.

- Native direct code generation from the AST to Linux x86-64 machine code with no bytecode interpreter on the production path.
- Dual-word value and type-tag slots with linear-scan register allocation, GPR and XMM loop pinning, constant hoisting, and counted-loop fast paths.
- Generational mark-sweep garbage collector with precise JIT frame maps, safepoint register snapshots, a thread-local collector per worker, and configurable memory budgets.
- Async/await concurrency on a pooled worker thread pool with cycle-safe cloning across thread-local arenas and cross-thread exception propagation.
- Native standard library with 18 modules: `ai`, `async`, `buffer`, `claw`, `crypto`, `csv`, `harness`, `http`, `io`, `json`, `math`, `net`, `orchestrator`, `simd`, `string`, `sync`, `system`, and `time`.
- Strict static validation with `-grammar` covering lexical rules, syntax, naming, duplicate declarations, unknown modules and methods, recursive local imports, and performance hints.
- Built-in terminal documentation and a native Language Server Protocol server over stdin/stdout.
- Zero external dependencies: only the C++26 standard library, compiler intrinsic headers, and allowlisted Linux/POSIX headers.
- Static Linux x86-64-v2 release binary with runtime AVX2 and AVX-512 dispatch for SIMD routines.

## Quick Start

```bash
# Install the user-local static release binary
curl -fsSL https://raw.githubusercontent.com/gtkrshnaaa/nevaarize/main/scripts/install.sh | bash

# Or build from source
git clone https://github.com/gtkrshnaaa/nevaarize.git
cd nevaarize
make

# Verify and run
./bin/nevaarize --version
./bin/nevaarize examples/basics.nva
./bin/nevaarize docs
```

Hello world:

```nva
print("Hello, Nevaarize!")
```

```bash
nevaarize hello.nva
```

## Language Snapshot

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

tasks = [Task("Deploy", 5), Task("Docs", 2)]
for (task in tasks) {
    if (task.priority >= 3) {
        print(task.name, score(task))
    }
}

result = await processTask(tasks[0])
print(result, "elapsedNs:", t.nanos())
```

Identifiers use camelCase for variables, functions, parameters, fields, and aliases, and PascalCase for structs. Underscores are rejected in all identifiers. Statements end at a newline, semicolon, or closing brace.

## Verification Snapshot

The repository is verified inside an isolated Docker sandbox that caps each container at 50 percent of currently free host CPU and RAM with a swap limit equal to the memory limit. The full gate runs through `./scripts/test.sh verify`.

- Release, stress-GC, ASan/LSan, and UBSan builds over golden, negative, and torture suites.
- Optimized JIT, no-opt JIT, reference evaluator, and IR optimizer differential parity across 10,000 seeded programs.
- Engine stability clusters covering semantic parity, user-error isolation, resource contract, sanitizers, fail-closed hardening, allocation fault injection, grammar matrix, bounded soak, differential parity, and backend regression.
- Computational adequacy score of 100/100 across semantic parity, resource policy, universality witnesses (Rule 110 and Brainfuck), HTTP hardening, and dependency policy.
- 1,266 verified example programs under release, stress-GC, ASan/LSan, and UBSan.
- TSan async/sync/HTTP/resolver checks, Valgrind checks, fuzzing, mechanical invariants, and the executable soundness model checker.
- Strict dependency policy audit before compilation and static binary linkage audit after linking.

See [Testing and Verification](Testing-and-Verification) for commands, the full gate matrix, and the difference between empirical evidence and a formal proof.

## Documentation Map

- [Repository README](https://github.com/gtkrshnaaa/nevaarize/blob/main/README.md): project overview, quick start, verification summary, and documentation index.
- [Language specifications in the repository](https://github.com/gtkrshnaaa/nevaarize/tree/main/docs/spec): formal grammar, type system, and concurrency specifications.
- [Standard library references in the repository](https://github.com/gtkrshnaaa/nevaarize/tree/main/docs/stdlib): canonical module pages used by `nevaarize docs module <name>`.
- [Runtime internals in the repository](https://github.com/gtkrshnaaa/nevaarize/tree/main/docs/internals): JIT architecture, runtime contract, soundness model, stability contract, backend guide, and dependency policy.
- [Security model](https://github.com/gtkrshnaaa/nevaarize/blob/main/docs/SECURITY.md): canonical threat model, trust boundaries, residual risks, deployment checklist, and verification mapping.
- [Static documentation site](https://gtkrshnaaa.github.io/nevaarize): generated language documentation pages.
- Terminal manual: run `nevaarize docs`, `nevaarize docs list`, `nevaarize docs all`, or `nevaarize docs module <name>`.

## Project Facts

| Item | Value |
|:---|:---|
| Current version | Nevaarize v0.2.3 |
| Language and runtime | C++26 with zero external dependencies |
| Target | Linux x86-64-v2 and newer, static release binary |
| SIMD dispatch | Runtime AVX2 and AVX-512 detection with scalar fallback |
| Standard library | 18 native modules |
| Example corpus | 1,266 verified `.nva` programs |
| License | MIT License |
| Repository | [github.com/gtkrshnaaa/nevaarize](https://github.com/gtkrshnaaa/nevaarize) |
| Issue tracking and wiki | GitHub Issues and this Wiki |

## Community and License

Nevaarize is public and open source under the MIT License. The project is currently developed and maintained by a single author, so external pull requests may not be reviewed or answered promptly. Please read the [Code of Conduct](Code-of-Conduct) and [Contributing and Development Workflow](Contributing-and-Development-Workflow) before opening issues or pull requests.
