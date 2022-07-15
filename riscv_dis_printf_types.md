# Disassembler: Fix `printf` types on `riscv-dis.c`

*   Branch: [`riscv-dis-printf-types`](https://github.com/a4lg/binutils-gdb/tree/riscv-dis-printf-types)
*   Tracking PR: [#24 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/24)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-July/121790.html) (2022-07-13)

# Issue Solved

On `printf`-like functions, `%x` requires `unsigned`, not `int`.

This patch fixes such instances.
