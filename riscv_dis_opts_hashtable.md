# Disassembler: Use faster hash table

*   Branch: [`riscv-dis-opts-hashtable`](https://github.com/a4lg/binutils-gdb/tree/riscv-dis-opts-hashtable)
*   Tracking PR: [#4 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/4)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-July/121672.html) (2022-07-09)

# Conflicts With

*   Pending: [Disassembler: Implement "generic subsets"](./riscv_dis_generics) (PATCH v1 only)  
    It also changes the core disassembler.  Note that the latest version depends on this patchset.
*   Pending (RFC): [Disassembler: Check shift amount against XLEN (Idea 1)](./riscv_dis_shift_xlen)  
    It also changes the core disassembler.

# [Project: Disassembler Performance Improvements](./proj_dis_perf_improvements_1)

Aggregate performance benchmark should be available [here](./proj_dis_perf_improvements_1).

1.  (You are here) Disassembler: Use faster hash table
2.  [Disassembler: Minor optimizations (batch 1)](./riscv_dis_opts_minor_1)
3.  [Disassembler: Cache instruction class support](./riscv_dis_opts_cache_support)

# Feature Description

This patchset intends to improve performance on disassembling RISC-V code (which may possibly contain invalid data).  It replaces `riscv_hash` (on `opcodes/riscv-dis.c`) with much faster data structure: sorted and partitioned hash table.

This is a technique actually used on SPARC architecture (`opcodes/sparc-dis.c`) and I simplified the algorithm even further. Unlike SPARC, RISC-V hashed opcode table is not a table to linked lists, it's just a table, pointing "start" elements in the sorted opcode list (per hash code) and a global tail.

I benchmarked some of the programs and I usually get 14-20% performance improvements while disassembling code section of compiled RISC-V ELF files (`objdump -d $FILE`).  That is on the border of significance and pretty nice for such a small modification (with about 11KB heap memory allocation on 64-bit environment).

This is not the end.  This structure significantly improves plain binary file handling (on objdump, `objdump -b binary -m riscv:rv[32|64] -D $FILE`).  I tested on a big vmlinux image with debug symbols and I got over 50% performance improvements.  This is partially due to the fact that, disassembling about one quarter of invalid "instruction" words required iterating over one thousand opcode entries (348 or more being vector instructions with OP-V, that can be easily skipped with this new data structure).  Another reason for this significance is it doesn't have various ELF overhead.

# Other Fixes

*   Matching/printing phase is splitted (just like [`riscv-dis-generics`](./riscv_dis_generics))

# Performance Improvements

On disassembling linked RISC-V ELF programs using `objdump`, performance improvements achieved by this patchset is usually about 14-20%.  Pretty good for such a simple change.

This is relative to the latest master (commit `1bc99604e84`).

## `objdump -d` (ELF)

| Program                          | Improvements | Notes              |
|:-------------------------------- | ------------:| ------------------ |
| Busybox 1.35.1 (`RV64GC`)        |   15.8-19.4% |                    |
| OpenSBI 1.1 (generic `fw_*.elf`) |   22.8-23.0% |                    |
| Linux kernel 5.18 (`vmlinux`)    |   14.6-15.8% |                    |
| Linux kernel 5.18 (`vmlinux.o`)  |     0.3-6.5% | Not finally linked |
| glibc (`libc.so.6`)              |   14.3-17.9% |                    |

## `objdump -d` (ELF-based archive)

| Program                          | Improvements |
|:-------------------------------- | ------------:|
| glibc (`libc.a`)                 |     1.1-1.7% |
| newlib (`libc.a`)                |     0.1-3.6% |

## `objdump -D` (binary)

| Program                          | Improvements |
|:-------------------------------- | ------------:|
| Linux kernel 5.18 (`vmlinux`)    |   69.4-90.2% |
| Random files (`/dev/urandom`)    |   92.6-95.7% |
| 1M (1048576) CSR instructions    |       104.2% |

## `gdb`: `disas` of near all code region

| Program                                          | Improvements |
|:------------------------------------------------ | ------------:|
| Linux kernel 5.18 (`vmlinux`) with debug info    |         1.3% |
| Linux kernel 5.18 (`vmlinux`) without debug info |         1.9% |
| OpenSBI 1.1 (generic `fw_*.elf`)                 |     3.0-3.2% |
| 1M (1048576) CSR instructions (ELF)              |        27.4% |

## Batch: `objdump -d` on Linux distribution

### Serial Run: All `/usr/bin` Programs

| System                                         |    N | Improvements |
|:---------------------------------------------- | ----:| ------------:|
| Ubuntu 22.04 LTS (image for HiFive Unmatched)  |  563 |        15.1% |
| Debian unstable (as of 2022-07-20)             |  269 |        15.3% |

### Parallel Run: Top 100 in Size (including data-only ELFs)

| System                                         |    N | Improvements |
|:---------------------------------------------- | ----:| ------------:|
| Ubuntu 22.04 LTS (image for HiFive Unmatched)  |  100 |         7.5% |
| Debian unstable (as of 2022-07-20)             |  100 |         1.3% |

### Parallel Run: All (including data-only ELFs)

| System                                         |    N | Improvements |
|:---------------------------------------------- | ----:| ------------:|
| Ubuntu 22.04 LTS (image for HiFive Unmatched)  | 7666 |         7.0% |
| Debian unstable (as of 2022-07-20)             |  946 |         2.4% |
