# Fix: Make `fli.h` also available to `Zfa` + `Zvfh`

*   Branch: [`riscv-zfa-fli-h-req`](https://github.com/a4lg/binutils-gdb/tree/riscv-zfa-fli-h-req)
*   Tracking PR: [#130 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/130)
*   Mailing List:
    *   Not yet

# Issue Solved

The documentation of the `Zfa` extension states that `fli.h` is available *if the `Zfh` or `Zvfh` extension is implemented* (both the latest and the oldest editions are checked).

This fact was not reflected in Binutils (`Zvfh` implies `Zfhmin`, not full `Zfh` extension and `fli.h` required `Zfh` and `Zfa` extensions).

This commit makes `fli.h` also available when both `Zfa` and `Zvfh` extensions are implemented.
