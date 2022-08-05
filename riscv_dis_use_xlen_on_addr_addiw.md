# Disassembler: Use `xlen` on `ADDIW` address sequence

*   Status: COMBINED  
    [Combined with another fixes and superseded by `riscv-dis-opts-batch-1`](./riscv_dis_opts_batch_1)
    *   Merging this patch is still valid.
*   Branch: [`riscv-dis-use-xlen-on-addr-addiw`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-dis-use-xlen-on-addr-addiw)
*   Tracking PR: [#23 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/23)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-July/121784.html) (2022-07-13)

# Issue Solved

Because XLEN for the disassembler is independently computed in the `riscv_disassemble_insn` function and stored as a variable `xlen`, we don't need to use `info->mach` to check whether XLEN is larger than 32.

This patch uses `xlen` instead of `info->mach`.
