# Extension Handling: Canonical ordering of `H`

*   Status: Merged for 2.39
*   Branch: [`riscv-h-canonical`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-h-canonical)
*   Tracking PR: [#15 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/15)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-June/121115.html) (2022-06-01)

# Issue Solved

For canonical ordering of `Zhinx` extension (and future `Zhinxmin` extension), it requires determining canonical order of `H`.
[I raised an issue and made a consensus that `H` will be placed after `V`](https://github.com/riscv/riscv-isa-manual/issues/837). Considering current software compatibility, `P`, `V`, `N` then `H` ordering is good for toolchain.

On GNU Binutils, this requires adding `h` character to `riscv_ext_canonical_order` in `bfd/elfxx.c`.
