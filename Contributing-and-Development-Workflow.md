# Contributing and Development Workflow

Nevaarize is public and open source under the MIT License. The project is currently developed and maintained by a single author, so external pull requests may not be reviewed or answered promptly. Please read the [Code of Conduct](Code-of-Conduct) first.

## Ways to Help

- Use the language and report clear bugs with a minimal reproduction, version, and environment details.
- Improve documentation clarity, examples, or wiki accuracy without changing language syntax.
- Share performance findings with a reproducible workload and checksum.
- Suggest architectural improvements that respect the zero-dependency, Linux x86-64, C++26 policy.

## Repository Layout

| Path | Responsibility |
|:---|:---|
| `core/include/` | C++26 headers for lexer, parser, AST, JIT compiler, code generation, GC, runtime policy, and docs. |
| `core/src/` | Core implementation: lexer, parser, grammar validator, evaluator, IR generator, optimizer, AST optimizer, docs, LSP, main, REPL. |
| `core/src/jit/` | JIT compiler, expression and statement code generation, runtime helpers, standard library bridges, JSON parser bridge. |
| `core/stdlib/` | Native C++26 standard library modules and headers. |
| `docs/` | Specifications, per-module references, internals, security model, installation, release, harness, and static site pages. |
| `examples/` | 1,266 verified `.nva` programs. |
| `languagebench/` | Benchmark suites, polyglot references, and comparison reports. |
| `scripts/` | `test.sh` sandbox runner, dependency policy guard, installer, packaging scripts. |
| `services/jobApi/` | Durable `/v1/jobs` product harness in Nevaarize. |
| `tests/` | Golden, negative, torture, differential, stability, invariants, fuzz, backend, product, docs, packaging, and policy suites. |
| `tasks/` | Local task records in `tasks/NNN-slug.md` with `tasks/CURRENT.md` as the active pointer. |

## Development Workflow

Nevaarize uses a local Task-Driven Development workflow:

1. Lock or create an active task in `tasks/CURRENT.md` before changing tracked files. Use the task helper installed by the workspace or `task-orchestration` skill.
2. Decompose multi-step work into acceptance criteria inside one cohesive task instead of creating fragmented file-by-file tasks.
3. Work on the `devv` branch. Configure git identity locally only with `git config --local user.name` and `git config --local user.email`.
4. Implement in small verified units and create atomic commits immediately after each unit, referencing the task such as `fix(lexer): ... (refs task-168)`.
5. Run the relevant gates inside the Docker sandbox with `./scripts/test.sh`.
6. Mark acceptance criteria complete with concrete command evidence, reset `tasks/CURRENT.md` to idle, and commit with `(closes task-NNN)`.
7. Keep `devv` aligned with `main` through normal fast-forward merges. Do not add GitHub Actions workflows unless explicitly requested.

## Coding Standards

- **Language and dependencies**: C++26 standard library, compiler intrinsic headers, and allowlisted POSIX/Linux headers only. No external libraries, package manifests, vendored code, prebuilt objects, or dynamic loading.
- **Target**: Linux x86-64-v2 baseline with runtime AVX2/AVX-512 detection for SIMD paths. Do not enable `-march=native`.
- **File design**: single-responsibility files with clear domain names, compact focused units around a soft ~150-line target, and co-located contracts where practical.
- **Runtime safety**: fail closed on malformed inputs, handles, and states; preserve strict IEEE-754 defaults; avoid silent fallbacks; protect GC roots and longjmp paths; never let C++ heap-owning locals live across a direct runtime raise.
- **Performance**: changes that affect hot loops need checksum parity, throughput floor, and RSS verification in `languagebench/bench_verified.nva` and the performance suite.
- **Documentation**: English only, technical and accurate, no emojis, no em dashes. Keep README, `docs/`, embedded docs in `core/src/docs*.cpp`, and this wiki synchronized.
- **Evidence**: every claim of success needs real command output and a zero exit code. Mock theater, tautological assertions, and mocking the unit under test are forbidden.

## Testing Inside the Sandbox

All builds, tests, sanitizers, fuzzers, and benchmarks run through `./scripts/test.sh`:

```bash
./scripts/test.sh build
./scripts/test.sh run --verify-jit tests/golden/01_arithmetic_and_promotion.nva
./scripts/test.sh all
./scripts/test.sh docs
./scripts/test.sh hygiene
./scripts/test.sh validator
./scripts/test.sh stability
./scripts/test.sh verify
```

The sandbox samples free host CPU and RAM, caps containers at 50 percent of free capacity, enforces a swap limit equal to memory limit, and refuses to start below safety floors. Do not run persistent services or toolchains on the host root.

## Debugging Tools

| Tool | Purpose |
|:---|:---|
| `./bin/nevaarize -grammar file.nva` | Static validation without execution. |
| `./bin/nevaarize --jit-no-opt script.nva` | Conservative JIT baseline. |
| `./bin/nevaarize --eval-oracle script.nva` | C++26 reference evaluator oracle. |
| `./bin/nevaarize --ir-opt script.nva` | AST to IRModule to Optimizer path. |
| `./bin/nevaarize --verify-jit script.nva` | Three-mode parity report with first differing byte offset. |
| `./scripts/test.sh shell` | Interactive sandbox shell. |
| `make debug`, `make asan`, `make ubsan`, `make stress-gc`, `make tsan` | Specialized builds inside the sandbox. |
| `NEVAARIZE_GC_VERIFY=1` | GC invariant verification in STRESS_GC builds. |
| `NEVAARIZE_FAIL_ALLOC_AT=<index>` | Debug-only allocation fault injection. |

## Adding or Changing a Standard Library Module

1. Implement the runtime header and source under `core/stdlib/include` and `core/stdlib/src`; add policy limits in `core/include/runtime_policy.hpp` when needed.
2. Wire the reference evaluator in `core/src/evaluator.cpp` (`evalStdlibCall`).
3. Add JIT bridge declarations in `core/include/jit_internal.hpp`, bridge implementations in `core/src/jit/*.cpp`, and dispatch in `core/src/jit/jit_expr.cpp`.
4. Register the module and case-insensitive method names in `core/src/grammar_registry.cpp` and update validator fixtures for valid metadata and unknown-method rejection.
5. Add deterministic runtime tests covering success, errors, malformed handles, boundaries, and mode parity across optimized JIT, no-opt JIT, and evaluator.
6. Update `docs/stdlib/<module>.md`, `docs/stdlib/README.md`, root README, embedded terminal docs in `core/src/docs_modules.cpp` and topic docs, and the corresponding GitHub Wiki page.
7. Wire the gate into `scripts/test.sh`, run targeted checks, then run `./scripts/test.sh verify` and record evidence before closing the task.

## Documentation Surfaces

Keep these synchronized when behavior, counts, commands, module lists, or environment tables change:

- Terminal guide: `nevaarize docs [topic|module|search|all]`, source in `core/src/docs*.cpp`, tests in `tests/docs/`.
- Root `README.md`.
- `docs/spec/`, `docs/stdlib/`, `docs/internals/`, `docs/harness/`, `docs/mddocs/`, `docs/pages/`.
- `docs/SECURITY.md` canonical security model.
- `docs/INSTALLATION.md`, `docs/RELEASE.md`, `docs/EDITORS.md`, `docs/PRODUCT_HARNESS.md`.
- This GitHub Wiki.

## Pull Request Checklist

- [ ] The change respects the MIT License and Code of Conduct.
- [ ] The change stays within the zero-dependency C++26 and Linux x86-64-v2 policy.
- [ ] Language syntax and grammar are unchanged unless explicitly approved.
- [ ] Relevant tests are added or updated with real assertions and real execution evidence.
- [ ] Relevant docs and wiki pages are updated.
- [ ] All authored text is English with no emojis and no em dashes.
- [ ] The full verification pipeline or the relevant sandbox gates pass.

Remember that review availability is limited because the project is maintained by a single author. Thank you for your patience and interest.

## Related Pages

- [Code of Conduct](Code-of-Conduct)
- [Security Policy](Security-Policy)
- [Testing and Verification](Testing-and-Verification)
- [Architecture Overview](Architecture-Overview)
