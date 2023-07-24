# Draft Extension: `Zfa`

*   Status: WITHDRAWN  
    (Christoph Müllner et al. upstreamed the support; my work is partially used)
*   Branch: [`riscv-zfa`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-zfa)
*   Tracking PR: [#56 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/56)
*   Mailing List:
    *   [REVIEW ONLY v1](https://sourceware.org/pipermail/binutils/2022-September/122938.html) (2022-09-18)

# Based On

*   [Draft Extension: `Zfb`](./riscv_zfb)

# Feature Description

This patchset implements the draft implementation of the `Zfa` extension (formerly the `Zfb` extension).

To implement `FLI` instructions, it requires new operand type (`'i'`), which accepts either:

*   Values: `0`...`29` (inclusive)  
    Unlike draft specification, it *does* allow not only decimal numbers but complex expressions. However, they are not tested *(intentionally)*.
*   `min` (encoded as `1`, equivalent to value `1`)
*   `inf` (encoded as `30`, decimal representation is invalid)
*   `nan` (encoded as `31`, decimal representation is invalid)
