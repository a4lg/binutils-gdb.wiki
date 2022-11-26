# RISC-V: Better support for long instructions (`64 < x <= 176 [bits]`)

*   Status: Approved by a global maintainer but waiting for arch maintainer before committing (for a couple of days)
*   Branch: [`riscv-long-insn-1`](https://github.com/a4lg/binutils-gdb/tree/riscv-long-insn-1)
*   Tracking PR: [#91 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/91)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-November/124516.html) (2022-11-19)
    *   [PATCH v2](https://sourceware.org/pipermail/binutils/2022-November/124596.html) (2022-11-23)
    *   [PATCH v3](https://sourceware.org/pipermail/binutils/2022-November/124643.html) (2022-11-25)
    *   [PATCH v4](https://sourceware.org/pipermail/binutils/2022-November/124661.html) (2022-11-25)

# Issue Solved

[Commit bb996692bd96](https://sourceware.org/git/?p=binutils-gdb.git;a=commit;h=bb996692bd9654d6f2345ab65742796d5fde6829) ("RISC-V/gas: allow generating up to 176-bit instructions with .insn") was suddenly merged into master by Jan Beulich.
Although this encoding is not considered frozen (see the section "Expanded Instruction-Length Encoding" in the ISA Manual), such attempt makes sense.

However, it was insufficient in some ways.
I quickly found a stack-based buffer overflow and [fixed that](./riscv_dis_print_insn_buf).
Besides that, I found following issues related to long (assembler: `.insn`-based, disassembler: unrecognized and printed as `.byte`) instructions:

1.  Assembler: False "value conflicts with instruction length" error
2.  Assembler: DWARF line number information is missing with big numbers
3.  Disassembler: Instruction is trimmed with 64-bits

# Related

*   [Fix: stack-based buffer overflow caused by `riscv_insn_length` change](./riscv_dis_print_insn_buf)
