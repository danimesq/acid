# Redox ARMv7 acid test coverage

This document tracks the work needed to run the Redox general-purpose test
suite on ARMv7-A / AArch32, initially targeting the Cortex-A7 / Allwinner H3.

## Architecture-sensitive tests

The current manifest includes an `x86` dependency selected only when
`target_arch = "x86_64"`. This is an architecture-specific test dependency,
not evidence that the entire suite is x86-only. Each test should state whether
it is architecture-independent, architecture-specific, or unsupported on the
target.

## Porting and validation checklist

- Build the test suite for the Redox ARMv7 target and resolve any dependencies
  that assume x86_64 or a 64-bit pointer width.
- Keep x86-specific tests behind their existing architecture conditions.
- Add ARMv7-appropriate coverage for exception handling, atomics, thread and
  process behavior, memory mapping, timers, and syscall ABI behavior where the
  relevant Redox interfaces are available.
- Run generic tests under the Cortex-A7 QEMU environment and classify failures
  as kernel/runtime defects, unsupported test assumptions, or test harness
  limitations.
- Add physical Orange Pi One results only after the corresponding test has
  actually run on the board.

## Status

**The suite's ARMv7 coverage is not yet established.** This document does not
claim that all tests currently compile or pass on AArch32.
