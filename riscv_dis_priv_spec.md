# Disassembler: Make ELF `priv-spec` overridable

*   Status: Waiting for [a prerequisite](./riscv_dis_opts_minor_1) to be Merged
*   Branch: [`riscv-dis-priv-spec`](https://github.com/a4lg/binutils-gdb/tree/riscv-dis-priv-spec)
*   Tracking PR: [#27 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/27)
*   Mailing List:
    *   Not yet

# Requires

*   [Disassembler: Minor optimizations (batch 1)](./riscv_dis_opts_minor_1)
    *   Requires: [Disassembler: Use faster hash table](./riscv_dis_opts_hashtable)

# Conflicts With

*   [Disassembler: Add `arch` disassembler option](./riscv_dis_arch)  
    It also touches pretty much the same location. Easy to rebase.

# Feature Description

This patchset makes disassembler option `priv-spec` overridable.

Current version of `priv-spec` requires:

*   Input ELF attributes are empty, or
*   the option matches ELF attributes.

However, there's a situation where making `priv-spec` overridable is useful:
when a program is written for "future" privileged specification but compiled with the "current" one.

This is not hypothetical.  OpenSBI is the prime example.

OpenSBI can be compiled with the RISC-V GNU Toolchain (with privileged specification version 1.11) but uses privileged specification 1.12 CSRs.  However, on disassembling OpenSBI `fw_*.elf`, it does not allow `-M priv-spec=1.12` to be specified and certain CSRs (such like `pmpaddr{16..63}` are not disassembled as names.

This patchset now allows `-M priv-spec=1.12` to override privileged specification to disassemble.
