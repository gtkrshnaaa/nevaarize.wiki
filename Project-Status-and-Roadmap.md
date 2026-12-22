# Project Status and Roadmap

## Current Status

Nevaarize is an active public engineering project at version `v0.2.3`. The compiler, runtime, standard library, verification suite, packaging pipeline, terminal manual, and Language Server Protocol server are implemented and verified within the documented Linux x86-64-v2 contract.

- Repository state: public, MIT licensed, developed and maintained by a single author.
- Default branch: `main`; development branch: `devv`.
- Runtime baseline: Linux x86-64-v2 static release binary.
- Verification: full pipeline through `./scripts/test.sh verify` with release, stress-GC, ASan/LSan, UBSan, TSan, Valgrind, differential, fuzz, invariants, adequacy, stability, backend, product, packaging, LSP, and full example corpus gates.
- Examples: 1,266 verified `.nva` programs.
- Standard library: 18 native modules with canonical Markdown references.
- Benchmarks: ten checksum-verified categories plus polyglot and backend comparison reports.

## Completed Foundations

- Native JIT compiler with dual-word stack frames, register pinning, loop fast paths, code buffer verification, executable memory transitions, and trap recovery.
- C++26 reference evaluator, AST validator, and IR optimizer path with multi-mode parity checks.
- Generational mark-sweep GC with precise frame maps, safepoint register snapshots, typed tracing, two-cycle aging, memory budgets, and invariant verification.
- Async/await worker pool with cycle-safe cross-thread cloning and exception propagation.
- 18 native standard library modules covering AI, async, buffers, HTML/Claw, crypto, CSV, harness transport, HTTP, IO, JSON, math, network, orchestrator, SIMD, string, sync, system, and time.
- Product harness with durable `/v1/jobs` API, authenticated endpoints, idempotency, cancellation, process-supervised workers, Prometheus metrics, and restart recovery.
- Capability masks, scrubbed child environments, rlimits, process groups, and monotonic sandbox policy.
- Deterministic local release packaging with manifest and SHA256 checksum.
- Embedded terminal documentation, static documentation site, and GitHub Wiki.
- Language Server Protocol server with diagnostics, hover, completion, and local import resolution.

## Engineering Boundaries and Non-Goals

The following are intentional boundaries rather than missing features:

- **No external runtime or library dependencies**: only the C++26 standard library and allowlisted Linux/POSIX interfaces are permitted.
- **No in-process TLS**: public traffic and outbound HTTPS APIs require an audited reverse proxy or sidecar adapter.
- **No built-in database, cache, or queue drivers**: integrate external systems behind private sidecar adapters.
- **No namespace or cgroup creation inside the runtime**: use systemd hardening or an outer container runtime for strong multi-tenant isolation.
- **No GitHub Actions or remote build service**: builds, tests, and release packaging are local and sandbox-driven.
- **No formal mechanized proof**: verification combines empirical gates, differential oracles, sanitizers, fuzzing, model checking, and mechanical audits.

## Optional Extensions

These items are optional future enhancements beyond the current verified baseline:

- Incremental application-level HTTP response streaming APIs on top of the existing bounded HTTP/1.1 implementation.
- A documented Unix-socket deployment profile for co-located reverse proxies.
- Additional sidecar protocol examples for databases, caches, queues, and third-party HTTPS APIs while keeping the runtime dependency-free.
- Continued performance tuning for generic indexed loops, task scheduling, and allocation-heavy workloads with checksum and RSS gates.
- Additional portability documentation outside the supported Linux x86-64-v2 contract if that scope is explicitly expanded later.

## Maintenance and Contribution Expectations

The project is public and open source, but currently maintained as an independent solo effort. The maintainer prioritizes correctness, verification evidence, and architectural consistency. External pull requests may not be reviewed or answered promptly. See [Code of Conduct](Code-of-Conduct) and [Contributing and Development Workflow](Contributing-and-Development-Workflow) for details.

## Related Pages

- [Project Overview](Project-Overview)
- [Testing and Verification](Testing-and-Verification)
- [Benchmarks and Performance](Benchmarks-and-Performance)
- [Release and Packaging](Release-and-Packaging)
