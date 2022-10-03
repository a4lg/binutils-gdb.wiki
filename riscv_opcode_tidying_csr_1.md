# Cleaning: Move RISC-V supervisor instructions after all unprivileged ones

*   Status: Merged for Binutils 2.40
*   Branch: [`riscv-opcode-tidying-csr-1`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-opcode-tidying-csr-1)
*   Tracking PR: [#67 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/67)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-October/123238.html) (2022-10-01)

# Issue Solved

This location of supervisor instructions is out of place (because many other privileged instructions are located at the tail but after the supervisor instructions,
we have many unprivileged instructions including bit manipulation / crypto / vector instructions).

Not only that, this is harmful to implement pseudoinstructions in the latest 'P'-extension proposal (`CLROV` and `RDOV`).

This patchset moves supervisor instructions after all unprivileged instructions and adjusts some indents.
