# Draft Extension: `ZiCond`

*   Status: WITHDRAWN  
    (Philipp Tomsich upstreamed the support)
*   Branch: [`riscv-zicond`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-zicond)
*   Tracking PR: [#97 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/97)
*   Mailing List:
    *   `ZiCondOps`: [REVIEW ONLY v1](https://sourceware.org/pipermail/binutils/2022-November/124750.html) (2022-11-29)
    *   `ZiCondOps`: [REVIEW ONLY v2](https://sourceware.org/pipermail/binutils/2022-November/124768.html) (2022-11-29)
    *   [REVIEW ONLY v3](https://sourceware.org/pipermail/binutils/2022-December/124854.html) (2022-12-01)

# Based On

*   [Draft Extension: `ZiCondOps`](./riscv_zicondops) (Conditional Operations)  
    Renamed from this branch.

# Feature Description

This patch adds support for early draft of the `ZiCond` extension, implementing 2 new conditional operations (implemented as custom instructions in some Ventana processors).

# References

*   [`ZiCond` repository](https://github.com/riscv/riscv-zicondops)
*   [Conditional Operations (topic)](https://lists.riscv.org/g/tech-unprivileged/message/310)
*   [Early Draft of `ZiCondOps`](https://lists.riscv.org/g/tech-unprivileged/attachment/310/0/riscv-zicondops-9922f1a.pdf)
