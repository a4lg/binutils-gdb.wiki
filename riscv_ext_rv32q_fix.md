# Fix: `RV32Q` conflict no longer exists

*   Status: Merged for 2.39
*   Branch: [`riscv-ext-rv32q-fix`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-ext-rv32q-fix)
*   Tracking PR: none
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-February/119655.html) (2022-02-07)

# Issue Fixed

`RV32Q` combination is no longer prohibited by the ISA Manual.

This restriction is introduced in binutils' `RV32E` support commit `7f99954970001cfc1b155d877ac2966d77e2c647`.  At that time, the latest ratified version of the RISC-V ISA Manual (version 2.2) stated that `Q` extension requires `RV64IFD`.

However, the next ratified version of the RISC-V ISA Manual (20190608-Base-Ratified) removed such limitation.
