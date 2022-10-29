# Draft Extension: `Smclic`

*   Branch: [`riscv-smclic`](https://github.com/a4lg/binutils-gdb/tree/riscv-smclic)
*   Tracking PR: [#85 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/85)
*   Mailing List:
    *   Not yet

# Feature Description

This patch adds support for the `Smclic` extension, software side of the Core Local Interrupt Controller.

This patch assumes following pull requests applied but still subject to change:

1.  [moved mclicbase, nvbits, clicinfo to parameters section](https://github.com/riscv/riscv-fast-interrupt/pull/284)
2.  [move xintstatus to read-only CSR address range](https://github.com/riscv/riscv-fast-interrupt/pull/285)

# References

*   [Core Local Interrupt Controller - Fast Interrupt](https://github.com/riscv/riscv-fast-interrupt)
