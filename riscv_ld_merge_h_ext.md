# Linker: Allow merging `H` extension

*   Status: Merged for Binutils 2.40
*   Branch: [`riscv-ld-merge-h-ext`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-ld-merge-h-ext)
*   Tracking PR: [#95 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/95)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-November/124679.html) (2022-11-26)

# Issue Solved

Because `riscv_merge_std_ext` function did not merge the `H` extension, linked executables lacked `H` extension when multiple objects are merged.

This issue is found while building OpenSBI with `H` extension (resulting ELF files did not contain `h1p0` in `Tag_RISCV_arch`).

This commit adds `'h'` to standard_exts variable to merge `H` extension.
