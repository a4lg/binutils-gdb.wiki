# Fix: stack-based buffer overflow caused by `riscv_insn_length` change

*   Status: Merged for Binutils 2.40 / GDB 13.1
*   Branch: [`riscv-dis-print-insn-buf`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-dis-print-insn-buf)
*   Tracking PR: None
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-October/123324.html) (2022-10-05)
    *   [PATCH v2](https://sourceware.org/pipermail/binutils/2022-October/123331.html) (2022-10-05)
    *   [PATCH v3](https://sourceware.org/pipermail/binutils/2022-October/123345.html) (2022-10-05)

# Issue Fixed

Because [commit bb996692bd9](https://sourceware.org/git/?p=binutils-gdb.git;a=commit;h=bb996692bd9654d6f2345ab65742796d5fde6829) "RISC-V/gas: allow generating up to 176-bit instructions with `.insn`" changed `riscv_insn_length`, it broke a part of both opcodes and GDB.

This patchset provides short-term solution to prevent stack-based buffer overflow.
