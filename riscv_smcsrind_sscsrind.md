# Draft Extension: `Smcsrind` and `Sscsrind`

*   Branch: [`riscv-smcsrind-sscsrind`](https://github.com/a4lg/binutils-gdb/tree/riscv-smcsrind-sscsrind)
*   Tracking PR: [#125 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/125)
*   Mailing List:
    *   [REVIEW ONLY v1](https://sourceware.org/pipermail/binutils/2023-August/128973.html) (2023-08-11)
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2023-August/129122.html) (2023-08-21)

# Feature Description

This commit adds indirect CSR access extensions (`Smcsrind` / `Sscsrind`) and their CSRs based on the latest documentation:
<https://github.com/riscv/riscv-indirect-csr-access/releases/tag/v1.0.0-rc2>

Because six CSRs are duplicates of `Smaia` / `Ssaia` extensions, it adds complex CSR handling for those.
