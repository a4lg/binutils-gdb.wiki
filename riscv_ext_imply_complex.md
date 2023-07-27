# Extensions: Complex implications

*   Branch: [`riscv-ext-imply-complex`](https://github.com/a4lg/binutils-gdb/tree/riscv-ext-imply-complex)
*   Tracking PR: [#112 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/112)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2023-July/128639.html) (2023-07-27)

# Issue Solved

This branch intends to reflect rather complex implications derived from `C` and either `F` or `D`.

They are the expansions related in this context:

| Before          | After Expansion                                |
|-----------------|------------------------------------------------|
| `C`             | `C` + `Zca`                                    |
| `C` + `F`       | `C` + `Zca` + `Zcf`         + `F` (RV32)       |
| `C` + `F`       | `C` + `Zca`                 + `F` (RV64)       |
| `C` + `F` + `D` | `C` + `Zca` + `Zcf` + `Zcd` + `F` + `D` (RV32) |
| `C` + `F` + `D` | `C` + `Zca`         + `Zcd` + `F` + `D` (RV64) |

It also touches GAS' `.option norvc` directive to disable `C` extension and its subsets (`Zca`, `Zcf` and `Zcd`).

Because this change might be possibly breaking, it should be carefully reviewed.
