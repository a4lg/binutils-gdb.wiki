# RISC-V: Test refinements (Batch 1)

*   Branch: [`riscv-test-refine-1`](https://github.com/a4lg/binutils-gdb/tree/riscv-test-refine-1)
*   Tracking PR: [#86 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/86)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-November/124195.html) (2022-11-05)
        *   [PING^1](https://sourceware.org/pipermail/binutils/2022-November/124531.html) (2022-11-20)

# Feature Description

After mapping symbol with ISA string support, we can merge multiple testcases.
At the same time, we can increase the coverage.

This patchset:

1.  Makes minor tidyings
2.  Adds small testing utilities
3.  Combines multiple testcases
4.  Improves test coverage
    *   Add "no required extensions" testcases
    *   Uses different registers per operand (as long as allowed)
