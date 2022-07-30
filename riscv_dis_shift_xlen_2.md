# Disassembler: Check shift amount against XLEN (Idea 2)

*   Status: Pending (RFC)
*   Branch: [`riscv-dis-shift-xlen-2`](https://github.com/a4lg/binutils-gdb/tree/riscv-dis-shift-xlen-2)
*   Tracking PR: [#25 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/25)
*   Mailing List:
    *   Not yet

# Conflicts With

*   Pending (RFC): [Disassembler: Check shift amount against XLEN (Idea 1)](./riscv_dis_shift_xlen)  
    This is mutually exclusive idea of fixing shift amount issue.
*   [Disassembler: Fix `printf` types on `riscv-dis.c`](./riscv_dis_printf_types)  
    It also touches the same location. Merging is easy (this patch takes precedence).

Unlike idea 1, conflicts are minimal.

# Issue Solved

In the disassembler, there's no validation whether shift amount is valid on specific architecture.

[Idea 1 patchset](./riscv_dis_shift_xlen) fixes that by adding `xlen` argument to `match_func` (in opcode entries).

Idea 2 patchset (this patchset) fixes that by printing `invalid0x[SHAMT]` instead of actual shift width (`SHAMT` in hexadecimal).

# Styling Support

This patchset supports styling.
Invalid shift amounts are printed as `text`, not `immediate`.

![`invalid0x20` (an invalid shift amount) has different color than `0x15` (a valid shift amount)](img/riscv-dis-shift-xlen-2-styling.png)
