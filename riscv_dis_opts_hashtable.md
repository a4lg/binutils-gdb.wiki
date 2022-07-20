# Disassembler: Use faster hash table

*   Branch: [`riscv-dis-opts-hashtable`](https://github.com/a4lg/binutils-gdb/tree/riscv-dis-opts-hashtable)
*   Tracking PR: [#4 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/4)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-July/121672.html) (2022-07-09)

# Conflicts With

*   Pending: [Disassembler: Implement "generic subsets"](./riscv_dis_generics)  
    It also changes the core disassembler.
*   Pending (RFC): [Disassembler: Check shift amount against XLEN (disassembler)](./riscv_dis_shift_xlen)  
    It also changes the core disassembler.

# [Project: Disassembler Performance Improvements](./proj_dis_perf_improvements_1)

Aggregate performance benchmark should be available [here](./proj_dis_perf_improvements_1).

1.  (You are here) Disassembler: Use faster hash table
2.  [Disassembler: Minor optimizations (batch 1)](./riscv_dis_opts_minor_1)
3.  [Disassembler: Cache instruction class support](./riscv_dis_opts_cache_support)

# Feature Description

This patchset intends to improve performance on disassembling RISC-V code (which may possibly contain invalid data).  It replaces `riscv_hash` (on `opcodes/riscv-dis.c`) with much faster data structure: sorted and partitioned hash table.

This is a technique actually used on SPARC architecture (`opcodes/sparc-dis.c`) and I simplified the algorithm even further. Unlike SPARC, RISC-V hashed opcode table is not a table to linked lists, it's just a table, pointing "start" elements of the sorted opcode list (sorted by hash code) and a global tail.

I benchmarked some of the programs and I measure somewhat between 14-20% performance increase while disassembling code section of RISC-V ELF files (`objdump -d $FILE`).  That is on the border of significance and pretty nice for such a small modification (with about 11KB heap memory allocation on 64-bit environment).

This is not the end.  This structure significantly improves plain binary file handling (on objdump, `objdump -b binary -m riscv:rv[32|64] -D $FILE`).  I tested on a big vmlinux image with debug symbols and I got over 50% performance improvements.  This is due to the fact that, disassembling about one quarter of invalid "instruction" words required iterating over one thousand opcode entries (348 or more being vector instructions with OP-V, that can be easily skipped with this new data structure).

# Other Fixes

*   Matching/printing phase is splitted (just like [`riscv-dis-generics`](./riscv_dis_generics))
*   `Zfinx` with `-M numeric` generates correct disassembly (just like [`riscv-float-combined`](./riscv_float_combined))

# Performance Improvements

On disassembling linked RISC-V ELF files using `objdump`, performance improvements achieved by this patchset is about 14-20%.  Pretty good for such a simple change.

This is relative to the latest master (commit `76e4fa70e79`; when benchmarked on 2022-07-19).

## `objdump` (ELF)

| Program                          | Improvements | Notes              |
|:-------------------------------- | ------------:| ------------------ |
| Busybox 1.35.1 (`RV64GC`)        |   17.5-20.0% |                    |
| OpenSBI 1.1 (generic `fw_*.elf`) |   17.0-19.2% |                    |
| Linux kernel 5.18 (`vmlinux`)    |   15.2-15.9% |                    |
| Linux kernel 5.18 (`vmlinux.o`)  |     0.5-6.9% | Not finally linked |
| glibc (`libc.so.6`)              |   13.8-18.9% |                    |

## `objdump` (ELF-based archive)

| Program                          | Improvements |
|:-------------------------------- | ------------:|
| glibc (`libc.a`)                 |     1.6-2.0% |
| newlib (`libc.a`)                |     0.7-4.1% |

## `objdump` (binary)

| Program                          | Improvements |
|:-------------------------------- | ------------:|
| Linux kernel 5.18 (`vmlinux`)    |   69.5-89.0% |
| Random files (`/dev/urandom`)    |   94.3-95.3% |
| 1M (1048576) CSR instructions    |       103.8% |

## `gdb`: `disas` of near all code region

| Program                                          | Improvements |
|:------------------------------------------------ | ------------:|
| Linux kernel 5.18 (`vmlinux`) with debug info    |         1.5% |
| Linux kernel 5.18 (`vmlinux`) without debug info |         2.5% |
| OpenSBI 1.1 (generic `fw_*.elf`)                 |     3.0-3.7% |
| 1M (1048576) CSR instructions (ELF)              |        24.9% |
