# Project: Disassembler Performance Improvements

1.  [Disassembler: Use faster hash table](./riscv_dis_opts_hashtable)
2.  [Disassembler: Minor optimizations (batch 1)](./riscv_dis_opts_minor_1)
3.  [Disassembler: Cache instruction class support](./riscv_dis_opts_cache_support)

# Aggregate Performance Improvements

On disassembling linked RISC-V ELF files using `objdump`, performance improvements achieved by this project is about 26-36%.  Isn't it nice to have?

Note that a few percent may be compensated by future non-performance changes.

This is relative to the latest master (commit `76e4fa70e79`; when benchmarked on 2022-07-19).

## `objdump` (ELF)

| Program                          | Improvements | Notes              |
|:-------------------------------- | ------------:| ------------------ |
| Busybox 1.35.1 (`RV64GC`)        |   30.3-35.3% |                    |
| OpenSBI 1.1 (generic `fw_*.elf`) |   32.9-36.4% |                    |
| Linux kernel 5.18 (`vmlinux`)    |   26.8-29.0% |                    |
| Linux kernel 5.18 (`vmlinux.o`)  | (-0.3)-11.2% | Not finally linked |
| glibc (`libc.so.6`)              |   27.9-31.7% |                    |

Due to extra overhead handling many debugging information and symbols, disassembling `*.o` will be relatively slower.

## `objdump` (ELF-based archive)

| Program                          | Improvements |
|:-------------------------------- | ------------:|
| glibc (`libc.a`)                 |     1.9-2.4% |
| newlib (`libc.a`)                |     3.5-7.0% |

Due to extra archive file handling, disassembler performance improvements are not large enough.

## `objdump` (binary)

| Program                          | Improvements |
|:-------------------------------- | ------------:|
| Linux kernel 5.18 (`vmlinux`)    |  94.4-117.7% |
| Random files (`/dev/urandom`)    | 121.0-126.0% |
| 1M (1048576) CSR instructions    |       395.3% |

## `gdb`: `disas` of near all code region

| Program                                          | Improvements |
|:------------------------------------------------ | ------------:|
| Linux kernel 5.18 (`vmlinux`) with debug info    |        30.5% |
| Linux kernel 5.18 (`vmlinux`) without debug info |        90.2% |
| OpenSBI 1.1 (generic `fw_*.elf`)                 |   74.6-77.4% |
| 1M (1048576) CSR instructions (ELF)              |       212.1% |
