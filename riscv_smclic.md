# Draft Extension: `Smclic` and other CLIC extensions

*   Branch: [`riscv-smclic`](https://github.com/a4lg/binutils-gdb/tree/riscv-smclic)
*   Tracking PR: [#85 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/85)
*   Mailing List:
    *   [REVIEW ONLY v1](https://sourceware.org/pipermail/binutils/2022-November/124754.html) (2022-11-29)
    *   [REVIEW ONLY v2](https://sourceware.org/pipermail/binutils/2023-September/129439.html) (2023-09-12)

# Feature Description

This patch adds support for software-side extensions in the Core Local Interrupt Controller.

1.  `Smclic`
2.  `Ssclic`
3.  `Suclic` (partial support only)
4.  `Smclicshv`
5.  `Smclicconfig`

# References

*   [Core Local Interrupt Controller - Fast Interrupt](https://github.com/riscv/riscv-fast-interrupt)
