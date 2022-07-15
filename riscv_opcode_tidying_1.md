# Cleaning: Opcode Tidying (Batch 1)

*   Branch: [`riscv-opcode-tidying-1`](https://github.com/a4lg/binutils-gdb/tree/riscv-opcode-tidying-1)
*   Tracking PR: [#14 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/14)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-July/121691.html) (2022-07-09)

# Conflicts With

*   Upcoming (Pending): [Disassembler: Support special (non-standard) encodings](./riscv_dis_support_special_encodings)  
    It also touches definition of `fence.i`.

# Issue Solved

It refines the code so that latest names are primarily used.  It also removes unused instructions.
