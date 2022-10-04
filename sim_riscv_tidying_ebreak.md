# `sim/riscv`: Complete tidying up with SBREAK

*   Status: Merged for GDB 13.1
*   Branch: [`sim-riscv-tidying-ebreak`](https://github.com/a4lg/binutils-gdb/tree/old/sim-riscv-tidying-ebreak)
*   Tracking PR: [#43 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/43)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/gdb-patches/2022-September/191675.html) (2022-09-04)

# Based On

*   [Cleaning: Opcode Tidying (Batch 1)](./riscv_opcode_tidying_1)  
    This patchset is originally the simulator part of this patchset (split completed).

# Issue Solved

This commit removes `SBREAK`-related references on the simulator as it's renamed to `EBREAK` in 2016 (the RISC-V ISA, version 2.1).
