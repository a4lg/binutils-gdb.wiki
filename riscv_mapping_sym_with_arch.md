# RISC-V: Support mapping symbols with ISA string

*   Status: WITHDRWAN  
    (implemented by Nelson)
*   Branch: [`riscv-mapping-sym-with-arch`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-mapping-sym-with-arch)
*   Tracking PR: [#36 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/36)
*   Mailing List:
    *   [RFC PATCH v1](https://sourceware.org/pipermail/binutils/2022-August/122364.html) (2022-08-11)

# Based On

*   [GAS: Use `bool` on `riscv_set_options` members](./riscv_gas_use_bool_set_options)

# Feature Description

It implements the [mapping symbols with ISA string as proposed by Kito Cheng](https://github.com/riscv-non-isa/riscv-elf-psabi-doc/pull/196).
