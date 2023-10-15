# Linker: Preparation for more generic linker relaxation (Batch 1)

*   Branch: [`riscv-linker-relax-1`](https://github.com/a4lg/binutils-gdb/tree/riscv-linker-relax-1)
*   Tracking PR: [#134 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/134)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2023-October/129952.html) (2023-10-14)
    *   [PATCH v2](https://sourceware.org/pipermail/binutils/2023-October/129959.html) (2023-10-15)

# Feature Description

This is a part of my attempt to implement [Qualcomm's proposal of Code Size Reduction Instructions](https://lists.riscv.org/g/tech-profiles/topic/101784675#332).

However, this patch set alone is generic and improves general readability and maintainability (specifically around PC-relative relocations).
