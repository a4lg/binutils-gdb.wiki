# Extension: Multiple extensions from RISC-V Profiles

*   Status: Approved and PATCH 1/2 is merged for Binutils 2.40 (waiting for PATCH 2/2 for further clarification)
*   Branch: [`riscv-profile-exts`](https://github.com/a4lg/binutils-gdb/tree/riscv-profile-exts)
*   Tracking PR: [#82 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/82)
*   Mailing List:
    *   [REVIEW ONLY v1](https://sourceware.org/pipermail/binutils/2022-November/124155.html) (2022-11-03)
    *   [PATCH v2](https://sourceware.org/pipermail/binutils/2023-January/125843.html) (2023-01-30)
    *   [PATCH v3](https://sourceware.org/pipermail/binutils/2023-January/125845.html) (2023-01-30)
    *   [PATCH v4](https://sourceware.org/pipermail/binutils/2023-July/128616.html) (2023-07-26)

# Feature Description

It implements:

1.  20 platform property/capability extensions  
    (each denoting certain property / capability of the platform)
2.  (Already merged) `Ssstateen` extension (supervisor/hypervisor view of the `Smstateen` extension)

# References

*   [The latest draft of RISC-V Profiles](https://github.com/riscv/riscv-profiles/blob/main/profiles.adoc)

In specific,

*   "REVIEW ONLY v1" is based on the version 0.9-draft with [`Svptead` proposal](https://github.com/riscv/riscv-profiles/issues/81)
*   "PATCH v2" and "PATCH v3" are based on [the version 0.9.2](https://github.com/riscv/riscv-profiles/releases/tag/v0.9.2)
*   "PATCH v4" is based on [the ratified specification](https://github.com/riscv/riscv-profiles/releases/tag/v1.0)
