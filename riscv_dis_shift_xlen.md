# Disassembler: Check shift amount against XLEN (Idea 1)

*   Status: WITHDRAWN  
    [superseded by new idea `riscv-dis-shift-xlen-2`](./riscv_dis_shift_xlen_2)
*   Branch: [`riscv-dis-shift-xlen`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-dis-shift-xlen)
*   Tracking PR: [#6 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/6)
*   Mailing List:
    *   [RFC PATCH v1](https://sourceware.org/pipermail/binutils/2022-May/120956.html) (2022-05-23)

# Conflicts With

*   [Combined floating point enhancements](./riscv_float_combined)  
    It's currently incompatible with the patchset above because it adds new match functions (without `xlen` argument).
*   [Disassembler: Use faster hash table](./riscv_dis_opts_hashtable)  
    It also changes the core disassembler.
*   Pending (RFC): [Disassembler: Check shift amount against XLEN (Idea 2)](./riscv_dis_shift_xlen_2)  
    This is mutually exclusive idea of fixing shift amount issue.

# Issue Solved

In the disassembler, there's no validation whether shift amount is valid on specific architecture.

This patchset changes that by adding `xlen` argument to `match_func` (in opcode entry).
