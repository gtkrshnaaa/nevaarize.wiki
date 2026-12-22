# Examples

Nevaarize ships with 1,266 verified `.nva` example programs covering language fundamentals, standard library modules, algorithms, systems patterns, backend services, and benchmark fixtures.

## Corpus Layout

| Directory | Files | Description |
|:---|---:|:---|
| `examples/algorithm/` | 15 | Sorting, searching, math, geometry, dynamic programming |
| `examples/backend/` | 1 | Resilient HTTP service fixture |
| `examples/benchmarks/` | 1 | Benchmark suite |
| `examples/harness/` | 2 | Headless JSON harness and worker examples |
| `examples/modules/` | 6 | Multi-file local import system |
| `examples/richcodesample/` | 1,219 | Broad algorithm, systems, and language samples |
| `examples/stdlibtest/` | 4 | CSV, JSON, string, and Claw standard library tests |
| `examples/*.nva` | 12 | Standalone basics, async, maps, exceptions, SIMD, and concurrency samples |
| **Total** | **1,266** | Full corpus verified across release, stress-GC, ASan/LSan, and UBSan |

## Running Examples

```bash
./bin/nevaarize examples/basics.nva
./scripts/test.sh run examples/basics.nva
./scripts/test.sh run --verify-jit examples/asyncAwait.nva
./scripts/test.sh run examples/modules/main.nva
bash examples/runExamples.sh
```

Full corpus gates:

```bash
./scripts/test.sh examples-stress
./scripts/test.sh examples-valgrind
./scripts/test.sh verify
```

## Notable Entry Points

- `examples/basics.nva`: variables, arithmetic, control flow, functions, and output.
- `examples/asyncAwait.nva`: async functions, task handles, and `await`.
- `examples/concurrentStress.nva`: concurrent async workload. Excluded from Valgrind due to multi-billion-iteration runtime; covered by stress-GC, ASan/LSan, and TSan.
- `examples/gcDemo.nva` and `examples/gcStress.nva`: allocation and collection behavior.
- `examples/exceptionDemo.nva`: `try`/`catch`/`finally` and explicit `throw`.
- `examples/mapDemo.nva`: typed map keys and mutation.
- `examples/simdTest.nva`: vector helpers and runtime SIMD dispatch.
- `examples/modules/`: local imports resolved relative to the importing source file.
- `examples/harness/`: headless JSON harness and worker isolation examples.
- `examples/backend/`: HTTP service and backend hardening fixtures.
- `examples/stdlibtest/`: standard library smoke programs for CSV, JSON, string, and Claw.
- `examples/richcodesample/`: 1,219 standalone programs spanning algorithms, data structures, concurrency, text, math, compression, graphs, parsing, and systems topics.
- `examples/algorithm/`: focused algorithm and math samples.

## Algorithm Backlog Record

The repository includes a reconciled 245-case algorithm backlog record under `todo/planned-uncompleted-work/`. The `./scripts/test.sh backlog` gate verifies the inventory, completed checkboxes, target existence under `examples/richcodesample/`, zero-pending status, documentation hygiene, and clean release execution of all 245 targets.

See [Testing and Verification](Testing-and-Verification) for the full test pipeline and [Getting Started](Getting-Started) for first-program guidance.
