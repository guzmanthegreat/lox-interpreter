# Lox Interpreter — Garbage Collection

This stage documents and tests the mark-sweep garbage collector in the
cumulative C bytecode VM from `../chapter 22-23/clox/`. The collector manages
strings, functions, closures, classes, instances, bound methods, natives, and
upvalues without requiring Lox programs to free objects explicitly.

## Features

- Allocations trigger collection when the heap crosses the next-GC threshold.
- Root marking covers the VM stack, active call frames, open upvalues, globals,
  compiler state, and the interned `init` string.
- Gray-stack tracing blackens each reachable object and follows its references.
- White strings are removed from the intern table before unreachable objects are
  swept and freed.
- Closure and upvalue references remain reachable while captured variables are
  active or closed over.
- The collector can be stress-tested with `-DCLOX_DEBUG_STRESS_GC`.

## Build and run

From the repository root:

```sh
cc -std=c99 -Wall -Wextra -O2 \
  -DCLOX_DEBUG_STRESS_GC "chapter 22-23/clox"/*.c \
  -lm -o /tmp/clox-chapter26
/tmp/clox-chapter26 "chapter 26/tests/gc.lox"
```

Expected output:

```text
captured
done
```

The Chapter 26 tests use temporary closures to create reclaimable object graphs
while retaining one closure and its captured value for the final assertions.
