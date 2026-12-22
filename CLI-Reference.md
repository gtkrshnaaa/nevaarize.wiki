# CLI Reference

The `nevaarize` binary runs scripts, validates source, exposes the interactive REPL, prints built-in developer documentation, and hosts the Language Server Protocol server.

## Synopsis

```text
nevaarize [options] [script.nva] [script arguments...]
nevaarize -grammar <file.nva|directory> [more paths...]
nevaarize docs [topic|command]
nevaarize guide [topic|command]
nevaarize lsp
```

## Options

| Option | Purpose |
|:---|:---|
| `-h`, `--help` | Print the short CLI usage summary and exit `0`. |
| `-v`, `--version` | Print compiler version and build identity and exit `0`. |
| `-i`, `--interactive`, `--repl`, `-repl` | Start the native JIT interactive REPL. |
| `-grammar <path> [path...]` | Run the static validator on files or directories. Directories are walked recursively for `.nva` files. Prints diagnostics plus summary counts and exits `1` when any error is found; otherwise `0`. Naming warnings and performance hints do not fail validation. Passing no path is a usage error. |
| `--jit-no-opt` | Execute with JIT specializations disabled. Useful as a conservative JIT baseline for comparison. |
| `--eval-oracle` | Execute with the native C++26 reference AST evaluator instead of JIT. Serves as the independent semantic oracle for parity tests. |
| `--ir-opt` | Run the AST to IRModule to Optimizer pipeline and code generation unless `--eval-oracle` is also selected. |
| `--verify-jit` | Run the script in optimized JIT, no-opt JIT, and reference evaluator modes in isolated child processes, then compare exit code and byte output. Prints a PASS line or a divergence report with the first differing byte offset. Cannot be combined with `--jit-no-opt`, `--eval-oracle`, or `--ir-opt`. |
| `nevaarize lsp` | Run the Language Server Protocol server over stdin/stdout using Content-Length framed JSON-RPC 2.0. |

Tokens after the script path are not parsed as compiler options. They are forwarded to the script and exposed through `system.args()` and `system.argv()`.

## Script Execution Examples

```bash
nevaarize examples/basics.nva
nevaarize app.nva alpha beta
nevaarize --jit-no-opt examples/basics.nva
nevaarize --eval-oracle examples/basics.nva
nevaarize --ir-opt examples/basics.nva
nevaarize --verify-jit tests/golden/01_arithmetic_and_promotion.nva
nevaarize -grammar examples/basics.nva
nevaarize -grammar examples/
```

## REPL

```bash
./bin/nevaarize -i
./bin/nevaarize --interactive
./bin/nevaarize --repl
```

REPL commands are `exit`/`quit`, `help`, `clear`, and `reset`. The REPL uses the native JIT and preserves global variables and user function definitions across turns. Compiled pages are kept writable during compilation and switched to executable before invocation.

## Documentation Commands

| Command | Behavior |
|:---|:---|
| `nevaarize docs` | Show the documentation index with topics, modules, and command usage. |
| `nevaarize docs list` | Print topics, aliases, and standard library module names. |
| `nevaarize docs <topic>` | Print a topic guide. Topics support aliases such as `overview`, `getting-started`, `cli`, `language`, `types`, `stdlib`, `security`, `environment`, `testing`, `internals`, `development`, `examples`, and `troubleshooting`. |
| `nevaarize docs module <name>` | Print the reference for one standard library module. When canonical docs are available at `docs/stdlib/<name>.md`, the full Markdown page is printed; otherwise the embedded module summary is printed. |
| `nevaarize docs stdlib <name>` | Alias for `nevaarize docs module <name>`. |
| `nevaarize docs <module-name>` | Short form for printing a module reference. |
| `nevaarize docs modules` | Print the directory of all standard library modules. |
| `nevaarize docs search <query terms>` | Case-insensitive search across topic metadata, embedded topic text, and module summaries. Missing query arguments exit `1`. |
| `nevaarize docs all` | Print the complete embedded manual: all topics followed by all module summaries. |
| `nevaarize docs --help` | Print docs command usage and environment notes. |
| `nevaarize guide [arguments...]` | Exact alias for `nevaarize docs [arguments...]`. |

Set `NEVAARIZE_DOCS_DIR` to an explicit docs root. Canonical module files are read from `$NEVAARIZE_DOCS_DIR/stdlib/<name>.md`. If the variable points to a missing directory, embedded summaries are used.

## LSP Command

```bash
nevaarize lsp
```

The server implements Content-Length framed JSON-RPC 2.0 over stdin/stdout and supports `initialize`, `initialized`, `shutdown`, `exit`, `textDocument/didOpen`, `didChange`, `didClose`, `hover`, and `completion`. Diagnostics come from the static validator. Hover covers keywords, built-ins, standard library modules, and identifiers. Completion covers global names and module methods after aliases. See [Editor Integration](Editor-Integration).

## Exit Codes

| Code | Meaning |
|:---|:---|
| `0` | Success, including help, version, docs topics, docs search with no matches, and successful script execution. |
| `1` | Lexical, syntax, validation, runtime, usage, or docs lookup errors. |
| `2..126` | User-defined `system.exit(code)` values masked with `code & 0xFF`. |
| `127` | Reserved for child exec failure in orchestrator and worker contexts. |
| `128 + signal` | Signal-terminated child or process status reported by runtime maps. |
| `137` | Timeout or forced cancellation exit code in worker and orchestrator status maps. |

Explicit `system.exit(code)` calls use `code & 0xFF`.

## Diagnostics

- Lexer and parser errors include source line and column plus a caret pointer with UTF-8 safe rendering for control and non-ASCII bytes.
- `-grammar` diagnostics show `[Lline:Ccolumn]`, message, rule class, and summary counts. Imported file errors are prefixed with the imported file path.
- Runtime errors print `Runtime error: ...` on stderr and exit `1`.
- `--verify-jit` prints a divergence report if any mode differs, including the first differing byte offset.
- Editor diagnostics from `nevaarize lsp` use zero-based LSP ranges, severity mapping, rule codes, and `source = "nevaarize"`.

## Environment Variables

Resource limits and runtime behavior are controlled by `NEVAARIZE_*` environment variables. See [Environment and Resource Limits](Environment-and-Resource-Limits) for the complete table.

## Related Pages

- [Getting Started](Getting-Started)
- [Language Reference](Language-Reference)
- [Testing and Verification](Testing-and-Verification)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
