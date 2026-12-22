# Environment and Resource Limits

Nevaarize reads runtime limits and policy values from `NEVAARIZE_*` environment variables. Capability masks are monotonic: the startup mask sets the ceiling, runtime calls can only clear bits, and child processes inherit intersected masks with scrubbed environments. Values of `0` mean unlimited or disabled where documented.

## Resource Policy Table

All configurable limits are read from the process environment when the corresponding subsystem starts, except JSON limits which are read per operation. A value of `0` means unlimited where supported. Capability masks are monotonic: `NEVAARIZE_CAPABILITY_MASK` sets the startup ceiling, `harness.setCapabilities` only clears bits, and `orchestrator.setCapabilities(handle, mask)` assigns per-job child masks intersected with the parent mask. Child processes scrub non-allowlisted environment variables and apply `PR_SET_NO_NEW_PRIVS`, dumpability disabling, `umask 077`, core/no-file/file-size/CPU/memory/process rlimits, closed extra descriptors, and process-group timeout kills.

| Variable | Purpose | Default |
|:---|:---|:---|
| `NEVAARIZE_MAX_MEMORY_BYTES` | Tracked GC heap byte budget | Container cgroup memory limit when present, otherwise unlimited |
| `NEVAARIZE_MAX_PARSE_DEPTH` | Parser nesting depth limit | `16384` |
| `NEVAARIZE_MAX_CALL_DEPTH` | JIT call depth limit override | Derived from thread stack bounds |
| `NEVAARIZE_EVALUATOR_MAX_CALL_DEPTH` | Reference evaluator call depth limit | `16384` |
| `NEVAARIZE_JSON_MAX_BYTES` | JSON payload byte limit | Unlimited |
| `NEVAARIZE_JSON_MAX_DEPTH` | JSON nesting depth limit | `512` |
| `NEVAARIZE_MAX_HANDLES` | Per-manager buffer, view, stream, socket, file, session, and orchestrator job handle limit | Unlimited |
| `NEVAARIZE_MAX_ASYNC_QUEUE` | Async thread pool queue limit | Unlimited |
| `NEVAARIZE_BUFFER_MAX_BYTES` | Single buffer capacity limit | Unlimited |
| `NEVAARIZE_BUFFER_MAX_TOTAL_BYTES` | Aggregate buffer capacity limit | Unlimited |
| `NEVAARIZE_HARNESS_MAX_LINE_BYTES` | Harness line frame limit | Unlimited |
| `NEVAARIZE_HARNESS_MAX_JOBS` | Initial concurrent job cap | Unlimited |
| `NEVAARIZE_ORCHESTRATOR_MAX_JOBS` | Open orchestrator job handle cap (`0` unlimited except handle cap) | `64` |
| `NEVAARIZE_ORCHESTRATOR_MAX_OUTPUT_BYTES` | Per-stream captured output ceiling; non-positive restores default | `1048576` |
| `NEVAARIZE_ORCHESTRATOR_DEFAULT_TIMEOUT_MS` | Default per-job orchestrator execution timeout (`0` disabled) | `0` |
| `NEVAARIZE_ORCHESTRATOR_SHUTDOWN_GRACE_MS` | Default graceful cancel grace before forced kill | `1000` |
| `NEVAARIZE_WORKER_MEMORY_BYTES` | Worker and child process address-space limit (`0` disables) | `536870912` |
| `NEVAARIZE_WORKER_NOFILE` | Worker and child process `RLIMIT_NOFILE` limit | `256` |
| `NEVAARIZE_WORKER_FSIZE_BYTES` | Worker and child process `RLIMIT_FSIZE` limit | `67108864` |
| `NEVAARIZE_WORKER_MAX_PROCESSES` | Worker and child process `RLIMIT_NPROC` limit | `256` |
| `NEVAARIZE_JOB_API_MAX_CONCURRENT` | Durable job store running worker limit (`1..64`) | `4` |
| `NEVAARIZE_JOB_API_MAX_QUEUE` | Durable job store queued job cap (`0` unlimited) | `64` |
| `NEVAARIZE_JOB_API_DEFAULT_TIMEOUT_MS` | Default durable job timeout | `30000` |
| `NEVAARIZE_JOB_API_MAX_TIMEOUT_MS` | Maximum durable job timeout | `300000` |
| `NEVAARIZE_JOB_API_MAX_OUTPUT_BYTES` | Per-stream durable job output ceiling | `1048576` |
| `NEVAARIZE_JOB_API_MAX_SCRIPT_BYTES` | Maximum durable job script size | `262144` |
| `NEVAARIZE_JOB_API_CANCEL_GRACE_MS` | Default durable job cancellation grace | `1000` |
| `NEVAARIZE_JOB_API_CHILD_CAPABILITY_MASK` | Child capability mask intersected with parent mask | `0` |
| `NEVAARIZE_HTTP_BIND_ADDR` | HTTP server numeric IPv4/IPv6 bind address | `0.0.0.0` |
| `NEVAARIZE_HTTP_MAX_HEADER_BYTES` | HTTP request and client response header limit (`0` unlimited) | `65536` |
| `NEVAARIZE_HTTP_MAX_BODY_BYTES` | HTTP request body limit (`0` unlimited) | `16777216` |
| `NEVAARIZE_HTTP_MAX_RESPONSE_BYTES` | HTTP client response body limit (`0` unlimited) | `16777216` |
| `NEVAARIZE_HTTP_READ_TIMEOUT_MS` | HTTP server total request read deadline (`0` disabled) | `5000` |
| `NEVAARIZE_HTTP_WRITE_TIMEOUT_MS` | HTTP server response write deadline (`0` disabled) | `5000` |
| `NEVAARIZE_HTTP_TIMEOUT_MS` | HTTP client total request timeout | `5000` |
| `NEVAARIZE_HTTP_MAX_CONNECTIONS` | HTTP server active connection limit (`0` unlimited) | `1024` |
| `NEVAARIZE_HTTP_WORKERS` | HTTP worker thread count (`0` automatic) | `0` |
| `NEVAARIZE_HTTP_KEEPALIVE_MAX_REQUESTS` | Maximum requests per server keep-alive connection | `1000` |
| `NEVAARIZE_HTTP_CLIENT_KEEPALIVE` | Enable client connection reuse (`0` disables) | `1` |
| `NEVAARIZE_HTTP_CLIENT_MAX_IDLE` | Idle client connections per thread (`0` disables; capped `64`) | `4` |
| `NEVAARIZE_HTTP_CLIENT_IDLE_TIMEOUT_MS` | Idle pooled client socket expiry (`0` disables; capped `300000`) | `30000` |
| `NEVAARIZE_HTTP_CLIENT_MAX_REQUESTS` | Requests before closing one pooled client connection (`0` unlimited) | `1000` |
| `NEVAARIZE_HOSTS_FILE` | Resolver hosts file override | `/etc/hosts` |
| `NEVAARIZE_RESOLV_CONF` | Resolver configuration path override | `/etc/resolv.conf` |
| `NEVAARIZE_DNS_PORT` | Resolver DNS port override | `53` |
| `NEVAARIZE_DNS_TIMEOUT_MS` | Resolver DNS query timeout override | Bounded runtime default |
| `NEVAARIZE_CAPABILITY_MASK` | Startup capability ceiling and inherited child mask (`0..15`); runtime setCapabilities is clear-only | `15` |
| `NEVAARIZE_FLOAT_REASSOC` | Enable floating-point loop reassociation (`1` opt-in; default strict IEEE-754) | Disabled |
| `NEVAARIZE_GC_VERIFY` | Enable GC invariant verification in STRESS_GC builds (`1`) | Disabled |
| `NEVAARIZE_FAIL_ALLOC_AT` | Debug-only allocation fault injection index; ignored in release | Disabled |
| `NEVAARIZE_LOG_LEVEL` | Minimum structured log level (`debug`, `info`, `warn`, `error`) | `info` |
| `NEVAARIZE_RENDER_MAX_DEPTH` | Container print recursion guard | Unlimited (cycles are detected) |
| `NEVAARIZE_RENDER_MAX_ELEMENTS` | Container print element limit | Unlimited |

### Documentation Environment

| Variable | Purpose | Default |
|:---|:---|:---|
| `NEVAARIZE_DOCS_DIR` | Explicit docs root for `nevaarize docs module <name>` canonical pages | Discovered from binary/CWD; embedded fallback |


## Capability Bits

| Bit | Value | Capability |
|:---|:---|:---|
| Bit 0 | `1` | Filesystem read |
| Bit 1 | `2` | Filesystem write |
| Bit 2 | `4` | Network |
| Bit 3 | `8` | Environment |

The default startup mask is `15` unless `NEVAARIZE_CAPABILITY_MASK` sets a lower ceiling. `harness.setCapabilities(mask)` can only clear bits and returns the effective mask. `orchestrator.setCapabilities(handle, mask)` assigns a per-job child mask intersected with the parent mask.

## Sandbox Runner Variables

`scripts/test.sh` reads `CONTAINER_RESOURCE_PERCENT` (default `50`), `BUILD_JOBS`, `CONTAINER_MIN_CPU_BUDGET` (default `0.5`), `CONTAINER_MIN_MEM_BUDGET_MB` (default `768`), `NEVAARIZE_TEST_IMAGE` (explicit Docker image override), and `SANDBOX_SECCOMP_UNCONFINED=1` only for TSan runs that need relaxed seccomp.

## Related Pages

- [Standard Library](Standard-Library)
- [Security Model](Security-Model)
- [Backend Deployment](Backend-Deployment)
- [Product Harness](Product-Harness)
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
