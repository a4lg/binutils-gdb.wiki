# psABI: Add testcase for DWARF register numbers

*   Status: Mostly merged for Binutils 2.40 / Now this is `fp` register test branch
*   Branch: [`riscv-psabi-dwarf-reg-tests`](https://github.com/a4lg/binutils-gdb/tree/riscv-psabi-dwarf-reg-tests)
*   Tracking PR: [#58 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/58)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-September/123056.html) (2022-09-23)
    *   [PATCH v2](https://sourceware.org/pipermail/binutils/2022-October/123448.html) (2022-10-08)

# Based On

*   [psABI: Assign DWARF register numbers to vector registers](./riscv_psabi_dwarf_vector_regs)  
    It was a subset of this patchset.

# Feature Description (Unmerged)

We also have to test `fp` (alias of `x8` or `s0`; I forgot to add this to the test).

# Feature Description (Merged)

Although it had `csr-dw-regnums.d` to test DWARF register numbers for CSRs, it didn't have DWARF register number test for GPRs/FPRs.
So, this patchset adds it.

The reason I split this (from [vector register patchset](./riscv_psabi_dwarf_vector_regs)) is these register numbers for GPRs/FPRs are widely accepted already and adding this test first makes possible to completely split [vector register patchset](./riscv_psabi_dwarf_vector_regs) and the DWARF register number test itself.
