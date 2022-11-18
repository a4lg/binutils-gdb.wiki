# Cleaning: Opcode Tidying (Batch 1)

*   Branch: [`riscv-opcode-tidying-1`](https://github.com/a4lg/binutils-gdb/tree/riscv-opcode-tidying-1)
*   Tracking PR: [#14 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/14)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-July/121691.html) (2022-07-09)
    *   [PATCH v2](https://sourceware.org/pipermail/binutils/2022-October/123707.html) (2022-10-19)
        *   [PING^1](https://sourceware.org/pipermail/binutils/2022-November/124194.html) (2022-11-05)
    *   [PATCH v3](https://sourceware.org/pipermail/binutils/2022-November/124369.html) (2022-11-15)
    *   [PATCH v4](https://sourceware.org/pipermail/binutils/2022-November/124472.html) (2022-11-18)

# Conflicts With

*   Upcoming (Pending): [Disassembler: Support special (non-standard) encodings](./riscv_dis_support_special_encodings)  
    It also touches definition of `fence.i`.
*   [RISC-V: Add `INSN_DREF` to memory read/write instructions](./riscv_opcode_dref)  
    It also touches definition of some T-Head custom instructions.

# Issue Solved

It refines the code so that latest names are primarily used.  It also removes unused instructions.
