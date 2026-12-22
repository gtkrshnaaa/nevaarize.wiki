# Garbage Collector

Nevaarize uses a thread-local, generational mark-sweep garbage collector implemented in `core/include/gc.hpp`. It is designed for low pause overhead, precise rooting from JIT frames, exact payload accounting, configurable memory budgets, and fail-closed behavior under allocation failure.

## Design Summary

- **Thread-local arenas**: each worker thread has its own `GarbageCollector` instance, so worker allocations and collections do not contend on a global heap lock.
- **Non-moving mark-sweep**: live objects never move during collection, which keeps JIT raw pointers and alias forwarding simple.
- **16-byte object header**: encodes mark, arena, young, age, and exact payload size bits without increasing header size. Payload sizes must fit below the `AGE_BIT` threshold.
- **Young and old lists**: new objects allocate in the young generation. Minor collections sweep only young objects, while full collections mark and sweep both generations.
- **Two-cycle age-based promotion**: a young object that survives its first minor collection receives `AGE_BIT`; if it survives a second minor collection it clears `YOUNG_BIT` and `AGE_BIT` and moves to the old list. Old objects never retain the age bit, and invariants enforce this.
- **Old-container scanning**: on promotion, reference-capable containers register in `oldContainers`. Minor collections trace old containers to find pointers into the young generation, so old-to-young references remain valid without scanning every old object.
- **Budget-aware allocation**: small allocations use `calloc`; allocations of 64 KiB or more use anonymous `mmap` and return memory with `munmap` during sweep so peak RSS tracks live data.

## Collection Triggers

- Minor collections run before a young allocation would cross the adaptive young byte or allocation threshold.
- A full collection runs every eight minor cycles, before a budget-exceeding allocation, or when a large reservation requires it.
- `NEVAARIZE_MAX_MEMORY_BYTES` sets the tracked GC heap byte budget. When unset, the runtime uses the container cgroup memory limit when available; otherwise it is unlimited.
- When allocation would exceed the effective budget, the collector attempts collection first when permitted, then raises a catchable out-of-memory error if the live set still cannot fit.
- Stress builds collect aggressively to expose missing roots; `NEVAARIZE_GC_VERIFY=1` runs `verifyInvariants()` after every collection and aborts on bookkeeping divergence.

## Precise Rooting

Runtime helpers and JIT bridges root values explicitly with `RootHandle` or `RootSet`. Each handle registers a stable pointer slot with the collector and removes it on scope exit.

JIT frames publish exact value-slot offsets:

1. **Explicit roots**: `markFromRoots()` walks registered root handles and validates each value through the live-payload lookup table.
2. **Precise JIT frame maps**: the function prologue calls `jit_gc_frame_push(rbp, scanBytes)` with the exact allocated slot range; the epilogue or unwind path calls `jit_gc_frame_pop_rbp(rbp)`. The collector reads only the first word of each 16-byte slot inside that range and never scans return addresses, stale helper frames, or arbitrary native stack words.
3. **Safepoint register snapshots**: an in-image trampoline saves XMM0-XMM15 and all 15 general-purpose registers, calls `jit_gc_safepoint_impl`, and restores them. Safepoints are emitted before runtime calls, allocation-capable expressions and statements, and loop preheader reservations.
4. **Deferred helper collection**: `JITExecutionGuard` increments the runtime guard depth, so allocation inside a helper cannot trigger collection while unrooted C++ locals are live. Collection resumes at the next JIT safepoint with exact frame maps and register snapshots.
5. **Dead slot clearing**: temporary stack slots are zeroed at statement boundaries so stale temporaries cannot retain unreachable objects.

## Typed Container Tracing

| Object | Tracing behavior |
|:---|:---|
| `JITString` | No nested pointers; never traversed. Immutable byte string with length. |
| `JITArray` | Traces live elements only when the array element type is a reference type; mixed arrays consult per-element tag bytes; packed int32 arrays are skipped; forwarded aliases trace their replacement pointer. |
| `JITMap` | Traces occupied entries only when the key or value tag is a reference type; forwarded aliases trace their replacement pointer. |
| `JITStruct` | Traces each field only when its companion type tag is a reference type. |
| Forwarding chains | Array and map growth may leave stale aliases marked by negative size whose first slot points to the replacement. Resolution follows at most 64 hops and validates each target header. |

## Error Paths and Allocation Failure

- `jit_try_alloc_string_copy` and try-allocation helpers return `nullptr` on failure so callers can release C++ locals before raising OOM through the JIT recovery boundary.
- Runtime bridges and standard library entry points run under `JITExecutionGuard`; C++ RAII objects must not be live when a direct `longjmp` raise occurs.
- Allocations are tracked before they become program-visible. Allocation failure does not leave partially visible objects or unreleased C++ heap resources.
- `NEVAARIZE_FAIL_ALLOC_AT` injects an allocation failure at a selected index in debug builds only; release builds ignore it. The stability suite sweeps this index under ASan/LSan.

## Invariants and Verification

`tests/invariants/gc_invariants.cpp` validates collector bookkeeping, root handles, young/old list membership, generation bits, age-bit restrictions, live-payload lookup, and full reclamation. The current suite includes aging, second-minor promotion, old retention across minor collection, and full collection reclamation.

Related gates:

- `./scripts/test.sh invariants` runs GC, codegen, bridge, handle, and model audits.
- `./scripts/test.sh stability` runs stress-GC, ASan/LSan, UBSan, resource-contract, soak, and allocation fault-injection clusters.
- `NEVAARIZE_GC_VERIFY=1` validates invariants after each collection in a stress-GC build.
- `./scripts/test.sh examples-stress` runs the full example corpus under stress-GC.

## Configuration

| Variable | Purpose | Default |
|:---|:---|:---|
| `NEVAARIZE_MAX_MEMORY_BYTES` | Tracked GC heap byte budget | Container cgroup limit when present, otherwise unlimited |
| `NEVAARIZE_GC_VERIFY` | Run invariant checks after collection in STRESS_GC builds | Disabled |
| `NEVAARIZE_FAIL_ALLOC_AT` | Debug-only allocation fault injection index | Disabled |

## Related Pages

- [JIT Compiler Architecture](JIT-Compiler-Architecture)
- [Runtime Contract](Runtime-Contract)
- [Soundness and Stability](Soundness-and-Stability)
- [Testing and Verification](Testing-and-Verification)
- [Environment and Resource Limits](Environment-and-Resource-Limits)
