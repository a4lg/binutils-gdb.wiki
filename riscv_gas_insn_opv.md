# GAS: Add `OP_V` to `.insn` directive

*   Status: Merged for 2.40
*   Branch: [`riscv-gas-insn-opv`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-gas-insn-opv)
*   Tracking PR: [#18 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/18)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-July/121680.html) (2022-07-09)
    *   [PATCH v2](https://sourceware.org/pipermail/binutils/2022-July/122052.html) (2022-07-28)

# Related

*   [GAS: Add `OP_P` to `.insn` directive](./riscv_gas_insn_opp)

# Feature Description

OP-V (`0x57`) is an opcode for vector instructions (defined on now ratified `V` extension).

It adds `OP_V` to named constants of `.insn` directive (note that replacing `-` with `_` is standard on GNU Binutils' `.insn` directive).

Although vector instruction encoding is not implemented in `.insn` directive, it will help future implementation of custom vector `.insn`.
