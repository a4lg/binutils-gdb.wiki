# Disassembler: Check shift amount against XLEN (Idea 2)

*   Branch: [`riscv-dis-shift-xlen-2`](https://github.com/a4lg/binutils-gdb/tree/riscv-dis-shift-xlen-2)
*   Tracking PR: [#25 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/25)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-July/122101.html) (2022-07-30)

# Conflicts With

*   [Disassembler: Fix `printf` types on `riscv-dis.c`](./riscv_dis_printf_types)  
    It also touches the same location. Merging is easy (this patch takes precedence).

Unlike idea 1, conflicts are minimal.

# Issue Solved

In the disassembler, there's no validation whether shift amount is valid on specific architecture.

[Idea 1 patchset](./riscv_dis_shift_xlen) fixes that by adding `xlen` argument to `match_func` (in opcode entries).

Idea 2 patchset (this patchset) fixes that by printing `invalid0x[SHAMT]` instead of actual shift width (`SHAMT` in hexadecimal).  If we don't have to print "unrecognized instruction" (such as `.4byte`) on instrucitons with invalid shift amounts, this patch would be the simplest solution for the invalid shift amount checking support on the disassembler.

# Styling Support

This patchset supports styling.
Invalid shift amounts are printed as `text`, not `immediate`.

![`invalid0x20` (an invalid shift amount) has different color than `0x15` (a valid shift amount)](img/riscv-dis-shift-xlen-2-styling.png)
