# GAS: Use `bool` on `riscv_set_options` members

*   Branch: [` riscv-gas-use-bool-set-options `](https://github.com/a4lg/binutils-gdb/tree/riscv-gas-use-bool-set-options)
*   Tracking PR: [#35 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/35)
*   Mailing List:
    *   Not yet

# Feature Description

All members of `struct riscv_set_options` are safe to be `bool`.

Making them from `int` to `bool` not just shrink the size of the structure, it improves clarity of the code.
