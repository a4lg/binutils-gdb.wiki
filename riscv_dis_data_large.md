# Disassembler: Print data using `.dword` on RV64

*   Status
    *   Waiting for prerequisites (to complete)
*   Branch: [`riscv-dis-data-large`](https://github.com/a4lg/binutils-gdb/tree/riscv-dis-data-large)
*   Tracking PR: [#40 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/40)
*   Mailing List:
    *   Not yet

# Feature Description

The disassembler has a feature to print 8-byte data with `.dword` but this is not utilized.
This patchset utilizes this feature but only on RV64.
