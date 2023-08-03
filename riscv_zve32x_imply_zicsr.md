# Extension: Implication from `Zve32x` to `Zicsr`

*   Status: Merged for Binutils 2.42
*   Branch: [`riscv-zve32x-imply-zicsr`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-zve32x-imply-zicsr)
*   Tracking PR: [#114 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/114)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2023-August/128770.html) (2023-08-03)

# Based On

*   [RISC-V: Fix CSR accessibility and implications](./riscv_fix_csr_access_and_imply)  
    This patch set was a part of it.

# Issue Solved

Logically, `Zve32x` (minimum vector subset) should have implied `Zicsr` because of vector CSRs but we couldn't conclude at Septemper 2022.

This time, [the author raised an issue](https://github.com/riscv/riscv-v-spec/issues/908) to clarify the dependency and [solved](https://github.com/riscv/riscv-v-spec/issues/909).

That means, implying `Zicsr` from `Zve32x` is now completely safe (although LLVM already implemented like this).
