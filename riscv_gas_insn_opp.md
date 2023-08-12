# GAS: Add `OP_P` to `.insn` directive

*   Branch: [`riscv-gas-insn-opp`](https://github.com/a4lg/binutils-gdb/tree/riscv-gas-insn-opp)
*   Tracking PR: [#129 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/129)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2023-August/128998.html) (2023-08-12)

# Related

*   [GAS: Add `OP_V` to `.insn` directive](./riscv_gas_insn_opv)

# Feature Description

OP-P (`0x77`) is an opcode originally intended for packed SIMD instructions (but its first use is approved for the vector cryptography extensions).

It adds `OP_P` to named constants of `.insn` directive (note that replacing `-` with `_` is standard on GNU Binutils' `.insn` directive).

Although vector / packed SIMD instruction encodings are not implemented in `.insn` directive, it will help future implementation of custom vector / packed SIMD `.insn`.
