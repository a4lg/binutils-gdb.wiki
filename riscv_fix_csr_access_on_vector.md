# RISC-V: Fix CSR accessibility on vector

*   Status: Merged for Binutils 2.40 (except some tests that are considered vector implication tests)
*   Branch: [`riscv-fix-csr-access-on-vector`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-fix-csr-access-on-vector)
*   Tracking PR: [#46 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/46)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-September/122771.html) (2022-09-08)

# Based On

*   [RISC-V: Fix CSR accessibility and implications](./riscv_fix_csr_access_and_imply)  
    This is accessibility subset.

# Feature Description

## Background

On the current version of GNU Binutils, CSRs with `CSR_CLASS_V` means they require the `V` extension.  However, there are a few vector subextensions that implement vector subsets (intended for embedded processors).

-   `Zve64d` (superset of `Zve64f`)
-   `Zve64f` (superset of `Zve32f` and `Zve64x`)
-   `Zve64x` (superset of `Zve32x`)
-   `Zve32f` (superset of `Zve32x`)
-   `Zve32x`

## Graph: Dependency graph of some vector/FP extensions and `Zicsr`
```
+-------> D ---+----> F -----> Zicsr
|         ^    |      ^
|         |    /      |
V ---> Zve64d ---> Zve64f ---> Zve64x
               \      |           |
               |      V           V
               +-- Zve32f ---> Zve32x
                                  |
                                  |
                                  +---> (Zicsr [should be added?])
```

## Actual Vector CSR Requirements

They also require general purpose vector CSRs (`vstart`, `vl`, `vtype` and `vlenb`).
So, corresponding `CSR_CLASS_V` with the `V` extension is inappropriate (they should require `Zve32x` instead, the minimum vector subset).

Remaining CSRs are:

*   `vxsat`
*   `vxrm`
*   `vcsr`

They are related to fixed-point arithmetic and 18.2 "`Zve*`: Vector Extensions for Embedded Processors" says:

> All `Zve*` extensions support all vector fixed-point arithmetic instructions (Vector Fixed-Point Arithmetic Instructions), except that `vsmul.vv` and `vsmul.vx` are not supported for `EEW=64` in `Zve64*`.

So, their minimum requirement shall be also `Zve32x`, not `V`.

As a consequence, we can conclude that changing requirements of `CSR_CLASS_V` from `V` to `Zve32x` is sufficient to avoid CSR accessibility warnings.

I didn't rename `CSR_CLASS_V` to `CSR_CLASS_ZVE32X` because the name gets difficult and there's already `INSN_CLASS_V` (effectively requires `Zve32x` with some exceptions).
