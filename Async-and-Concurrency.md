# Nevaarize Formal Language Specification: Concurrency & Async Architecture

## 1. Concurrency Model

Nevaarize provides high-throughput native multithreading using asynchronous function declarations (`async function`) and task synchronization primitives (`await`). Under the hood, tasks execute across an OS-level worker thread pool using hardware-parallel Linux threads (`pthread` / `std::jthread`).

## 2. Syntax & Semantics

### 2.1 Declaring Async Functions
An asynchronous function is prefixed with the `async` keyword:

```nva
async function computeBatch(batchId, size) {
    total = 0
    for (i in Range(0, size)) {
        total = total + (batchId * size + i)
    }
    return total
}
```

### 2.2 Invoking and Awaiting Tasks
Calling an `async function` does not block the caller. Instead, it dispatches the task to the background thread pool and immediately returns a lightweight task handle (type tag `10`: `ASYNC_HANDLE`):

```nva
handleA = computeBatch(1, 1000000)
handleB = computeBatch(2, 1000000)

// Tasks execute concurrently on distinct CPU cores

resultA = await handleA
resultB = await handleB
print("Total:", resultA + resultB)
```

## 3. Memory Safety & Thread Isolation

### 3.1 Thread-Local Garbage Collection
To eliminate lock contention and data races, each worker thread runs its own isolated `thread_local nevaarize::GarbageCollector jitGC` instance:
- Allocations triggered inside worker threads draw exclusively from the worker's private thread-local GC arena.
- Heap collections scan only the calling thread's stack space.
- Mutex contention on memory allocation is completely avoided.

### 3.2 Cross-Thread Exception Propagation
When an asynchronous worker encounters a runtime error or user exception (via `throw` or hardware signal):
1. The error does not terminate the host parent process or other concurrent workers.
2. The worker thread intercepts the exception and saves the error payload (message, value, type tag) directly into the `TaskHandle`.
3. When the parent thread executes `await handle`:
   - If the task completed successfully, the return value is unpacked into the caller's register/stack.
   - If the task failed with an exception, the exception is automatically re-thrown into the parent thread's JIT context, allowing standard `try / catch` handling:

```nva
async function riskyWorker(id) {
    if (id < 0) {
        throw "Invalid negative task ID"
    }
    return id * 100
}

task = riskyWorker(-1)

try {
    val = await task
} catch (e) {
    print("Caught async worker failure:", e)
}
```

### 3.3 Hardware Signal & Stack Bounds Protection
Hardware signals (such as SIGSEGV from stack exhaustion or out-of-bounds array access) in worker threads are trapped by per-thread recovery jump buffers (`current_async_task_env`). A trapped worker gracefully records the fault and transitions into the failed state rather than crashing the runtime.

---

## Practical Concurrency Surface

### Async Module

```nva
import stdlib async as a

async function compute(value) {
    return value * 2
}

task = compute(21)
print(a.status(task))
print(a.isTask(task))
result = await task
```

| Method | Purpose |
|:---|:---|
| `spawn(callable, args...)` | Submits a callable task and returns a task handle in the JIT runtime path. |
| `await(task)` | Waits for completion, returns the result, and re-throws worker exceptions. |
| `status(task)` | Returns `"pending"`, `"ready"`, or `"invalid"`. |
| `isTask(value)` | Returns `1` for a live task handle, otherwise `0`. |
| `free(task)` | Releases a task registry entry without awaiting it. |

`NEVAARIZE_MAX_ASYNC_QUEUE` caps queued tasks and applies backpressure. OOM while cloning arguments or receiving results raises a catchable runtime error. Task argument and result cloning preserves cyclic arrays, maps, and structs.

### Synchronization Module

The `sync` module provides:

- Mutexes: `mutexCreate`, `mutexLock`, `mutexUnlock`, `mutexIsLocked`, `mutexFree`.
- Read-write locks: `rwlockCreate`, `rwlockLockRead`, `rwlockUnlockRead`, `rwlockLockWrite`, `rwlockUnlockWrite`, `rwlockIsLocked`, `rwlockFree`.
- Wait groups: `waitGroupCreate`, `waitGroupAdd`, `waitGroupDone`, `waitGroupWait`, `waitGroupCount`, `waitGroupFree`.
- Semaphores: `semCreate`, `semWait`, `semPost`, `semFree`.
- Channels: `channelCreate`, `channelSend`, `channelRecv`, `channelTryRecv`, `channelClose`, `channelFree`, `channelSize`.
- Cancellation tokens: `cancelCreate`, `cancel`, `isCancelled`, `isset`, `cancelFree`.
- Atomics: `atomicCreate`, `atomicAdd`, `atomicGet`, `atomicSet`, `atomicCas`.

### Worker and Process Isolation

- `harness.runWorker` executes a script in a child process with scrubbed environment, inherited monotonic capability mask, `PR_SET_NO_NEW_PRIVS`, rlimits, process-group timeout kill, and captured stdout/stderr.
- `orchestrator` supervises long-running child process groups with capability masks, environment overrides, bounded output capture, timeouts, cancel tokens, and graceful signal escalation.
- `system.runProcess` provides a simpler bounded subprocess helper with scrubbed environment and process-group timeout handling.
- Worker heaps are isolated per thread. Values crossing worker boundaries are deep-cloned into the task shared arena.

### Determinism and Ordering

- `await` is the synchronization point for an individual task. Print ordering across concurrent workers is not deterministic unless the parent awaits tasks in a fixed order before printing.
- `--verify-jit` checks optimized JIT, no-opt JIT, and evaluator parity. Programs that print from concurrent workers without ordering are not suitable for byte-exact parity checks.
- Each thread has its own collector, so GC pauses and allocation thresholds do not create shared-heap lock contention.

See [Stdlib async](Standard-Library-async), [Stdlib sync](Standard-Library-sync), [Stdlib orchestrator](Standard-Library-orchestrator), and [Stdlib harness](Standard-Library-harness).
