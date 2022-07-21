# Disassembler: Add `arch` disassembler option

*   Status: Waiting for [a prerequisite](./riscv_dis_opts_minor_1) to be Merged
*   Branch: [`riscv-dis-arch`](https://github.com/a4lg/binutils-gdb/tree/riscv-dis-arch)
*   Tracking PR: [#1 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/1)
*   Mailing List:
    *   [RFC PATCH v1](https://sourceware.org/pipermail/binutils/2022-February/119639.html) (2022-02-05)
    *   [RFC PATCH v2](https://sourceware.org/pipermail/binutils/2022-February/119644.html) (2022-02-06)
    *   Not yet (since I changed the option name from `isa` to `arch`)

# Requires

*   [Disassembler: Minor optimizations (batch 1)](./riscv_dis_opts_minor_1)
    *   Requires: [Disassembler: Use faster hash table](./riscv_dis_opts_hashtable)

# Conflicts With

*   [Disassembler: Make ELF `priv-spec` overridable](./riscv_dis_priv_spec)  
    It also touches pretty much the same location. Easy to rebase.

# Feature Description

(TODO)
