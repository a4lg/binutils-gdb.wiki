# Disassembler: Fix `printf` types on `riscv-dis.c`

*   Status: WITHDRAWN  
    [Combined with another fixes and superseded by `riscv-dis-printf-styles-and-types-1`](./riscv_dis_printf_styles_and_types_1)
*   Branch: [`riscv-dis-printf-types`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-dis-printf-types)
*   Tracking PR: [#24 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/24)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-July/121790.html) (2022-07-13)

# Conflicts With

*   Pending (RFC): [Disassembler: Check shift amount against XLEN (Idea 2)](./riscv_dis_shift_xlen_2)  
    It also touches the same location.

# Issue Solved

On `printf`-like functions, `%x` requires `unsigned`, not `int`.

This patch fixes such instances.
