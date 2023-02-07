# Cleaning: BFD Tidying (Batch 1)

*   Branch: [`riscv-bfd-tidying-1`](https://github.com/a4lg/binutils-gdb/tree/riscv-bfd-tidying-1)
*   Tracking PR: [#105 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/105)
*   Mailing List:
    *   Not yet

# Feature Description

This commit replaces some `riscv_lookup_subset` calls to simpler `riscv_subset_supports` calls for tidying.

Although it could be applied to `E` as well, it might require version checking and excluded from tidying.
