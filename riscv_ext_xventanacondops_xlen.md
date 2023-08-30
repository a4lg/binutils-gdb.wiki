# Extension: Make `XVentanaCondOps` instructions RV64-only

*   Status: Approved (waiting for feedback from Ventana)
*   Branch: [`riscv-ext-xventanacondops-xlen`](https://github.com/a4lg/binutils-gdb/tree/riscv-ext-xventanacondops-xlen)
*   Tracking PR: [#132 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/132)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2023-August/129277.html) (2023-08-30)

# Issue Solved

Two instructions in the `XVentanaCondOps` vendor extension ― "vt.maskc" and "vt.maskcn" ― are defined for all XLEN values.
This is against [the manual](https://github.com/ventanamicro/ventana-custom-extensions/releases/download/v1.0.0/ventana-custom-extensions-v1.0.0.pdf) and LLVM.

Although those instructions are (in theory) XLEN-agonistic, it would be safer to disable those instructions on RV32 to prevent misuses.
