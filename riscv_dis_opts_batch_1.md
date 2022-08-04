# Disassembler: Core improvements and optimizations (batch 1)

*   Branch: [`riscv-dis-opts-batch-1`](https://github.com/a4lg/binutils-gdb/tree/riscv-dis-opts-batch-1)
    *   Rebased against [`riscv-dis-fix-addr`](./riscv_dis_fix_addr): [`riscv-dis-opts-batch-1.new`](https://github.com/a4lg/binutils-gdb/tree/riscv-dis-opts-batch-1.new)
*   Tracking PR: [#28 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/28)
*   Mailing List:
    *   Not yet

# Conflicts With

*   [Disassembler: Fix address printer](./riscv_dis_fix_addr)  
    It also touches the core disassembler.
    *   [Rebased branch](https://github.com/a4lg/binutils-gdb/tree/riscv-dis-opts-batch-1.new) is available
*   Pending: [Disassembler: Implement "generic subsets"](./riscv_dis_generics) (PATCH v1 only)  
    It also changes the core disassembler.  Note that the latest version depends on this patchset.
*   Pending (RFC): [Disassembler: Check shift amount against XLEN (Idea 1)](./riscv_dis_shift_xlen)  
    It also changes the core disassembler.

# Based On

*   [Disassembler: Use faster hash table](./riscv_dis_opts_hashtable)
*   [Disassembler: Minor optimizations (batch 1)](./riscv_dis_opts_minor_1)
*   [Disassembler: Cache instruction class support](./riscv_dis_opts_cache_support)
*   [Disassembler: Use `xlen` on `ADDIW` address sequence](./riscv_dis_use_xlen_on_addr_addiw)

# Feature Summary

To improve the core disassembler (both for performance and feature), this patchset now implements several optimizations for further performance on objdump and GDB.

It will be a prerequisite of upcoming core disassembler changes:

*   [Disassembler: `RV32E` support](./riscv_dis_rv32e)
*   [Disassembler: Add overridable `priv-spec` and `arch` options](./riscv_dis_arch_priv_spec)
*   [Disassembler: Implement "generic subsets"](./riscv_dis_generics)

Changes in this Patchset:

*   Various minor fixes
    (originally in...
        [(1)](./riscv_dis_use_xlen_on_addr_addiw)
        [(2)](./riscv_dis_opts_minor_1))
*   Split match/print steps on the disassembler ([originally in "generic subsets"](./riscv_dis_generics))
*   One time CSR hash table initialization ([previously in minor optimizations batch 1](./riscv_dis_opts_minor_1))
*   Minimize disassembler state initialization (general/arch-related) ([previously in minor optimizations batch 1](./riscv_dis_opts_minor_1))
*   [Use faster hash table on disassembling](./riscv_dis_opts_hashtable)
*   [Cache instruction support](./riscv_dis_opts_cache_support)

# Benchmarking System

This benchmark is performed on:

*   Ubuntu 22.04 LTS
*   AMD Ryzen 5 PRO 5650G processor

In the parallel run, I ran 6 parallel jobs with `-j6` (corresponding 6 cores; although the processor has 12 hardware threads, `-j12` just slowed the benchmark).

# Aggregate Performance Improvements

On disassembling linked RISC-V ELF programs using `objdump`, performance improvements achieved by this patchset is usually about 25-33%.  Isn't it nice to have?

Note that a few percent may be compensated by future non-performance changes.  In fact, some performance changes for `objdump -d` hurts GDB performance a bit because of extra initialization (which is caused per instruction on the current GDB design).

This is relative to the latest master at the time of the benchmack (commit `8aaafe957ce`).

## `objdump -d` (ELF)

| Program                          | Improvements | Notes              |
|:-------------------------------- | ------------:| ------------------ |
| Busybox 1.35.1 (`RV64GC`)        |   30.7-34.7% |                    |
| OpenSBI 1.1 (generic `fw_*.elf`) |   43.4-44.1% |                    |
| Linux kernel 5.18 (`vmlinux`)    |   28.0-30.2% |                    |
| Linux kernel 5.18 (`vmlinux.o`)  |    2.6-15.5% | Not finally linked |
| glibc (`libc.so.6`)              |   27.4-31.9% |                    |

Due to extra overhead handling many debugging information and symbols, disassembling `*.o` will be relatively slower.

Some overhead will be handled in [the next batch of the disassembler optimization](./riscv_dis_opts_batch_2).

## `objdump -d` (ELF-based archive)

| Program                          | Improvements |
|:-------------------------------- | ------------:|
| glibc (`libc.a`)                 |     7.7-8.3% |
| newlib (`libc.a`)                |    9.3-12.7% |

Due to extra archive file handling, disassembler performance improvements are not large enough.

Some overhead will be handled in [the next batch of the disassembler optimization](./riscv_dis_opts_batch_2).

## `objdump -D` (binary)

| Program                          | Improvements |
|:-------------------------------- | ------------:|
| Linux kernel 5.18 (`vmlinux`)    |   70.4-91.5% |
| Random files (`/dev/urandom`)    |  97.3-114.0% |
| 1M (1048576) CSR instructions    |       377.7% |

## `gdb`: `disas` of near all code region

| Program                                          | Improvements |
|:------------------------------------------------ | ------------:|
| Linux kernel 5.18 (`vmlinux`) with debug info    |        31.5% |
| Linux kernel 5.18 (`vmlinux`) without debug info |        87.5% |
| OpenSBI 1.1 (generic `fw_*.elf`)                 |   66.7-67.1% |
| 1M (1048576) CSR instructions (ELF)              |       204.6% |

## Batch: `objdump -d` on Linux distribution

### Serial Run: All ELF Files Under the Directory

| System                                         | Path       |    N | Improvements |
|:---------------------------------------------- | ---------- | ----:| ------------:|
| Ubuntu 22.04 LTS (image for HiFive Unmatched)  | `/usr/bin` |  563 |        26.3% |
| Debian unstable (as of 2022-07-20)             | `/usr/bin` |  269 |        26.6% |
| Ubuntu 22.04 LTS (image for HiFive Unmatched)  | `/usr/lib` | 6797 |        15.8% |
| Debian unstable (as of 2022-07-20)             | `/usr/lib` |  548 |        12.0% |

### Parallel Run: All (including data-only ELFs)

| System                                         |    N | Improvements |
|:---------------------------------------------- | ----:| ------------:|
| Ubuntu 22.04 LTS (image for HiFive Unmatched)  | 7666 |        13.2% |
| Debian unstable (as of 2022-07-20)             |  946 |         2.3% |

## Batch: `objdump -D` (as binary) on Linux distribution

### Serial Run: All ELF Files Under the Directory

| System                                         | Path       |    N | Improvements |
|:---------------------------------------------- | ---------- | ----:| ------------:|
| Ubuntu 22.04 LTS (image for HiFive Unmatched)  | `/usr/bin` |  563 |        50.0% |
| Debian unstable (as of 2022-07-20)             | `/usr/bin` |  269 |        43.2% |

### Parallel Run: All (including data-only ELFs)

| System                                         |    N | Improvements |
|:---------------------------------------------- | ----:| ------------:|
| Ubuntu 22.04 LTS (image for HiFive Unmatched)  | 7666 |        57.7% |
| Debian unstable (as of 2022-07-20)             |  946 |        44.9% |
