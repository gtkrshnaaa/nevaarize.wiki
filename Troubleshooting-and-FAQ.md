# Troubleshooting and FAQ

This page maps common diagnostics and operational questions to concrete fixes. The terminal guide is also available with `nevaarize docs troubleshooting`.

## Installation and Build

### `curl: (22) The requested URL returned error: 404`

The selected ref, tag, branch, or repository is invalid. Check `--ref` and `--repo`; the default ref is `main` and the default repository is `gtkrshnaaa/nevaarize`.

### `curl: command not found`

Install `curl` or run `scripts/install.sh` directly. The script falls back to Python 3 `urllib` for archive downloads when invoked directly.

### `Missing required command: make`, `tar`, or `python3`

Install the missing prerequisite. GNU Make, `tar`, Python 3, and a C++26 compiler are required.

### `No C++26 compiler found` or `C++26 mode is unavailable`

Install Clang 18 or newer, or GCC 14 or newer. You can also pass `--compiler /path/to/clang++` or `--compiler g++`.

### `Install directory is not writable`

Use a writable path such as `--install-dir "$HOME/.local/bin"` or run with sufficient permissions for the selected directory.

### `nevaarize: command not found` after installation

Add `$HOME/.local/bin` or your chosen install directory to `PATH` and open a new shell. The installer prints the exact export line.

### `Nevaarize requires Linux x86-64`

The release target supports Linux x86-64-v2 and newer only. Other platforms and architectures are outside the runtime contract.

### Sandbox refuses to start

The test runner refuses to start when free CPU or RAM headroom is below configured floors. Close heavy local processes or adjust `CONTAINER_MIN_CPU_BUDGET` or `CONTAINER_MIN_MEM_BUDGET_MB` only when appropriate. If the dedicated test image is unavailable, `scripts/test.sh` can fall back to a cached image or `NEVAARIZE_TEST_IMAGE`. Network-offline fallback is automatic when the Ubuntu archive is unreachable.

### Fuzz runs leave root-owned corpus directories

Fuzz runs can create root-owned directories under `tests/fuzz/corpus_*`. Remove them inside `./scripts/test.sh shell` or a sandbox container rather than changing host root permissions.

## Syntax, Naming, and Validator Diagnostics

### Underscore in an identifier

Underscores are rejected everywhere. Rename identifiers to camelCase for variables, functions, parameters, fields, and aliases, and PascalCase for structs. One clean lexer error is emitted per offending identifier.

### Invalid escape sequence or raw control character

Allowed string escapes are `\n`, `\t`, `\r`, `\\`, `\"`, `\'`, and `\0`. Raw control characters, raw newlines inside strings, newlines after a backslash, and trailing backslashes at end of file are rejected. Terminal diagnostics escape unsafe bytes as `byte 0xHH`.

### Invalid numeric literal

Floating-point literals require digits after the dot and a complete exponent when present. `1.`, `1e`, `1e+`, and numeric suffixes such as `12abc` are invalid.

### Unexpected token after `return`, `throw`, or `import`

End the statement with a newline or semicolon. `return` is valid only inside a function. Struct fields need commas, newlines, or semicolons. Duplicate parameters and duplicate fields are rejected.

### Missing parenthesis in conditions

`if`, `elif`, and `while` conditions require parentheses. Check unmatched braces and parentheses in block structure.

### Unknown standard library module or method

Supported modules are `ai`, `async`, `buffer`, `claw`, `crypto`, `csv`, `harness`, `http`, `io`, `json`, `math`, `net`, `orchestrator`, `simd`, `string`, `sync`, `system`, and `time`. Run `nevaarize docs module <name>` and check documented method names. Validator metadata is case-insensitive, but runtime paths reject unknown methods.

### Imported file not found, circular import, or imported syntax error

Local imports resolve relative to the importing file directory, not the current working directory. Use paths relative to that file and break import cycles. Imported diagnostics are prefixed with the imported file path.

### Undefined variable or function

Assign or declare before use. Function bodies may reference top-level variables declared later in the same file, but top-level use before assignment is rejected. Check declaration spelling and duplicate names or aliases.

### Struct constructor through an import alias is invalid

Imported structs are constructed by their unprefixed struct name. `alias.StructName(...)` is not a valid constructor call.

## Runtime Errors and Resource Limits

### Division by zero or signed integer overflow

Guard divisors and handle `INT64_MIN / -1` and `INT64_MIN % -1`. Runtime arithmetic failures raise deterministic, catchable errors.

### Maximum call stack depth exceeded

Reduce recursion or nesting, or raise the relevant policy limit through its `NEVAARIZE_*` environment variable when safe. Both the JIT call-depth guard and the evaluator native stack guard fail closed with a catchable error instead of crashing. See [Environment and Resource Limits](Environment-and-Resource-Limits).

### Capability-denied operations return sentinel values

The process starts with capability mask `15` or the `NEVAARIZE_CAPABILITY_MASK` startup ceiling. Capability reduction is monotonic: calling `harness.setCapabilities(15)` after dropping bits cannot restore them. Restart with a higher startup mask, or grant per-job child bits with `orchestrator.setCapabilities` from a parent that still holds them.

Typical return values: `io.ReadFile` returns an empty string, write operations return `0`, many native helpers return `-1`, and network or HTTP lifecycle failures return error handles or maps. HTTP server creation and routing may raise catchable errors.

### `--verify-jit` reports a divergence

Make the program deterministic. Remove PIDs, timestamps, unseeded randomness, and concurrent print ordering. Reproduce with `--jit-no-opt` and `--eval-oracle` separately, then compare printed values and map key order. Report engine parity defects with a reduced script and the first differing byte offset.

### Async task exceptions

Worker exceptions are stored in the task handle and re-thrown when awaited in the parent context, so `try`/`catch` around `await` handles them normally. Tasks that are never awaited should be released with `async.free(task)` to reclaim registry entries.

### Child process does not see an inherited secret variable

This is intentional environment scrubbing. Pass required variables explicitly with `orchestrator.setEnv` before starting the job. `NEVAARIZE_CAPABILITY_MASK` is reserved and rejected by `setEnv`.

### HTTP listener or client behavior

The built-in HTTP server and client are plain HTTP only. Terminate TLS at an audited reverse proxy. Keep the listener on `127.0.0.1` or a private network behind the proxy. The client rejects `https://` explicitly, does not follow redirects, does not decode compressed bodies automatically, and does not stream bodies.

## Documentation and Docs Module Pages

`nevaarize docs module <name>` loads canonical Markdown from `docs/stdlib/<name>.md` when available relative to the repository or `NEVAARIZE_DOCS_DIR`. Otherwise embedded summaries are used. Run from the repository root or set `NEVAARIZE_DOCS_DIR=/path/to/nevaarize/docs`.

## Useful Commands

```bash
./bin/nevaarize -grammar file.nva
./bin/nevaarize --eval-oracle file.nva
./bin/nevaarize --jit-no-opt file.nva
./bin/nevaarize --verify-jit file.nva
./bin/nevaarize docs search <keyword>
./bin/nevaarize docs troubleshooting
./scripts/test.sh validator
./scripts/test.sh docs
./scripts/test.sh hygiene
./scripts/test.sh stability
./scripts/test.sh verify
```

## Related Pages

- [Installation](Installation)
- [CLI Reference](CLI-Reference)
- [Language Reference](Language-Reference)
- [Environment and Resource Limits](Environment-and-Resource-Limits)
- [Security Model](Security-Model)
- [Testing and Verification](Testing-and-Verification)
