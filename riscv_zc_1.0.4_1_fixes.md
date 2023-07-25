# Extension: Code size reduction version 1.0.4-1

*   Status: Merged for Binutils 2.42
*   Branch: [`riscv-zc-1.0.4-1-fixes`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-zc-1.0.4-1-fixes)
*   Tracking PR: [#108 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/108)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2023-July/128551.html) (2023-07-24)

# Feature Description

It reflects clarifications on the version 1.0.4-1 of the code size reduction specification.

*   `Zcf` is not available on RV64.
*   `Zcf` implies `F` and `Zcd` implies `D`.
