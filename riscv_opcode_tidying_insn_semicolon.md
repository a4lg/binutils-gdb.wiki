# Cleaning: Remove semicolons from `DECLARE_INSN` entries

*   Status: Merged for Binutils 2.42
*   Branch: [`riscv-opcode-tidying-insn-semicolon`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-opcode-tidying-insn-semicolon)
*   Tracking PR: [#140 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/140)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2023-October/130051.html) (2023-10-19)

# Feature Description

It removes trailing semicolons from `DECLARE_INSN` entries to prevent future possible problems (and inconsistency issue).
