# Extension: `Smstateen`, `Sscofpmf` and `Sstc` CSRs

*   Status: Merged for 2.39
*   Branch: [`riscv-s-exts-csrs`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-s-exts-csrs)
*   Tracking PR: none
*   Mailing List:
    *   [PATCH v1 (including privileged architecture 1.12)](https://sourceware.org/pipermail/binutils/2022-January/119282.html) (2022-01-11)  
        See [riscv-priv-arch-1.12-csrs](./riscv_priv_arch_1.12_csrs) for details.
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-February/119858.html) (2022-02-24)  
        Separated from the privileged architecture 1.12.
    *   [PATCH v2](https://sourceware.org/pipermail/binutils/2022-May/120974.html) (2022-05-24)
    *   [PATCH v3](https://sourceware.org/pipermail/binutils/2022-June/121409.html) (2022-06-24)

# Feature Description

This patchset adds CSRs for recently ratified RISC-V extensions:

*   `Smstateen` (State Enable Extension)
*   `Sscofpmf` (Count Overflow and Mode-Based Filtering Extension)
*   `Sstc` ("`stimecmp` / `vstimecmp`" Extension)
