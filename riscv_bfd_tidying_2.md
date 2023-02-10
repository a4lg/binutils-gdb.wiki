# Cleaning and Optimization: Linker Relaxation Passes

*   Status: Merged for Binutils 2.41
*   Branch: [`riscv-bfd-tidying-2`](https://github.com/a4lg/binutils-gdb/tree/riscv-bfd-tidying-2)
*   Tracking PR: [#107 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/107)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2023-February/125974.html) (2023-02-10)

# Issue Solved

[Commit 43025f01a0c9 ("RISC-V: Improve link time complexity.")](https://github.com/a4lg/binutils-gdb/commit/43025f01a0c99c939e20e90a6e695741c14a925a) reduced the time complexity of the linker relaxation but some portions did not reflect this feature.

This commit fixes a comment describing each relaxation pass and reduces actual number of passes for the RISC-V linker relaxation from 3 to 2.

Though it does not change the functionality, it marginally improves the performance while linking large programs (with many relocations).
