# Extension: `Zvfh` and `Zvfhmin`

*   Status: Merged for Binutils 2.42
*   Branch: [`riscv-zvfh`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-zvfh)
*   Tracking PR: [#118 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/118)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2023-August/128780.html) (2023-08-03)

# Feature Description

This commit adds support for vector FP16 extensions: `Zvfh` and `Zvfhmin`.

This is based on:
1.  <https://github.com/riscv/riscv-v-spec/blob/master/v-spec.adoc#zvfhmin-vector-extension-for-minimal-half-precision-floating-point>
2.  <https://github.com/riscv/riscv-v-spec/blob/master/v-spec.adoc#zvfh-vector-extension-for-half-precision-floating-point>

Despite not having any new instructions, it will be necessary since those extensions are already implemented in GCC.

Note that however, in this commit, following dependencies are implemented.

1.  `Zvfhmin` → `Zve32f`
2.  `Zvfh` → `Zvfhmin` (not `Zvfh` → `Zve32f` as in the documentation)
3.  `Zvfh` → `Zfhmin`

This is because the instructions and configurations supported by the `Zvfh` extension is a strict superset of the `Zvfhmin` extension and `Zvfh` → `Zve32f` dependency is indirectly derived from that fact.
