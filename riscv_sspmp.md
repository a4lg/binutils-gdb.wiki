# Draft Extension: `Sspmp`

*   Branch: [`riscv-sspmp`](https://github.com/a4lg/binutils-gdb/tree/riscv-sspmp)
*   Tracking PR: [#94 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/94)
*   Mailing List:
    *   [REVIEW ONLY v1](https://sourceware.org/pipermail/binutils/2022-November/124756.html) (2022-11-29)

# Feature Description

This commit adds `Sspmp` extension (S-mode Physical Memory Protection (SPMP)) version 0.8 and its CSRs.

This is based on:
<https://github.com/riscv/riscv-spmp/blob/c1e38ede20e4fe0a534ec7e8302c99b2a0a0ca72/rv-spmp-spec.pdf>

Because CSR addresses are not determined, this branch comes with a instantiation script (`instantiate-sspmp.sh`).
