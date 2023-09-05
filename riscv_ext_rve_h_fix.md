# Fix: Add conflicting combination `E` and `H`

*   Status: Merged for Binutils 2.42
*   Branch: [`riscv-ext-rve-h-fix`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-ext-rve-h-fix)
*   Tracking PR: [#123 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/123)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2023-August/128898.html) (2023-08-08)

# Issue Solved

According to [the ratified privileged specification (version 20211203)](https://github.com/riscv/riscv-isa-manual/releases/tag/Priv-v1.12), it says:

> The hypervisor extension depends on an "I" base integer ISA with 32 x registers (RV32I or RV64I), not RV32E, which has only 16 x registers.

Also in the latest draft, it also prohibits `RV64E` with the `H` extension.

This commit prohibits the combination of `E` and `H` extensions.
