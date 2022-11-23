# Draft Extension: `Zisslpcfi`

*   Branch: [`riscv-zisslpcfi`](https://github.com/a4lg/binutils-gdb/tree/riscv-zisslpcfi)
*   Tracking PR: [#92 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/92)
*   Mailing List:
    *   Not yet

# Feature Description

This patchset implements `Zisslpcfi` extension, which is a control flow integrity extension which implements shadow stack and landing pads.

It also adds stub `Zimop` extension as a dependency from `Zisslpcfi`.

This is based on:
<https://github.com/riscv/riscv-cfi/tree/954358b90f86ba076494fa5e0d8cef43e7a05b3b>

Note that `riscv-cfi.pdf` in this commit is outdated.

Because CSR addresses are not determined, this branch comes with a instantiation script (`instantiate-zisslpcfi.sh`).
