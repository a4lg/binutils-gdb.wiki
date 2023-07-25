# GAS: Enable RVC when `Zca` is enabled via `.option arch`

*   Branch: [`riscv-gas-option-arch-zca`](https://github.com/a4lg/binutils-gdb/tree/riscv-gas-option-arch-zca)
*   Tracking PR: [#109 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/109)
*   Mailing List:
    *   Not yet

# Issue Solved

Since `Zca` extension is the new base for compressed instructions, this extension must be handled correctly.

Because it lacked handling of this extension in the `.option arch` directive handling, it adds handling for the `Zca` extension.
