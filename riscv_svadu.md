# Extension: `Svadu`

*   Status: Merged for Binutils 2.42
*   Branch: [`riscv-svadu`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-svadu)
*   Tracking PR: [#83 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/83)
*   Mailing List:
    *   [REVIEW ONLY v1](https://sourceware.org/pipermail/binutils/2022-November/124752.html) (2022-11-29)
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2023-September/129361.html) (2023-09-03)  
        (it has `[REVIEW ONLY]` subject prefix but intended to be `[PATCH v1]`)

# Feature Description

This patch adds support for the `Svadu` extension, controlling Hardware Updating of PTE A/D Bits.

While it does not define new instructions or new CSRs, it defines new CSR bits.

# References

*   [Hardware Updating of PTE A/D Bits (`Svadu`)](https://github.com/riscv/riscv-svadu)
