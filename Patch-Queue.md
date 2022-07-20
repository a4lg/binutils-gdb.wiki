For works in the past, see [Patches Processed](./Patches-Processed).

# Intended for 2.40

*   [Combined floating point enhancements](./riscv_float_combined)
*   [Extension: `Zmmul`](./riscv_zmmul)
*   [Disassembler: Make some instruction non-aliases](./riscv_dis_nonalias)
*   [Disassembler: Use faster hash table](./riscv_dis_opts_hashtable)
    *   Waiting for Parent Merge: [Disassembler: Minor optimizations (batch 1)](./riscv_dis_opts_minor_1)
        *   Waiting for Parent Merge: [Disassembler: `RV32E` support](./riscv_dis_rv32e)
        *   Waiting for Parent Merge: [Disassembler: Add `arch` disassembler option](./riscv_dis_arch)
        *   Waiting for Parent Merge: [Disassembler: Make ELF `priv-spec` overridable](./riscv_dis_priv_spec.md)
        *   Waiting for Parent Merge: [Disassembler: Cache instruction class support](./riscv_dis_opts_cache_support)
    *   Waiting for Parent Merge: [Disassembler: Implement "generic subsets"](./riscv_dis_generics)
*   [Disassembler: Use `xlen` on `ADDIW` address sequence](./riscv_dis_use_xlen_on_addr_addiw)
*   [Disassembler: Fix `printf` types on `riscv-dis.c`](./riscv_dis_printf_types)
*   [GAS: Improve "bits undefined" diagnostics](./riscv_gas_diag_unused_bits)
*   [GAS: Add `OP_V` to `.insn` directive](./riscv_gas_insn_opv)
*   [Cleaning: Opcode Tidying (Batch 1)](./riscv_opcode_tidying_1)
*   [I18N: Consistency Fix (June 2022)](./i18n_202206_1) (Mach-O portion)
*   [`sim/testsuite`: Trim extra path from arch](./sim_trim_path_from_arch)

# Preparing for 2.40

*   Waiting for Some Merge: [Disassembler: Support special (non-standard) encodings](./riscv_dis_support_special_encodings)
*   Pending (RFC): [Disassembler: Check shift amount against XLEN (Idea 1)](./riscv_dis_shift_xlen)
*   Pending (RFC): [Disassembler: Check shift amount against XLEN (Idea 2)](./riscv_dis_shift_xlen_2)

# Proposed


# Unratified (wait to be frozen)

*   [Extension: `Zihintntl`](./riscv_zihintntl)
*   [Draft Extension: `Smrnmi`](./riscv_smrnmi) (Resumable NMI)
*   [Draft Extension: `Zfb`](./riscv_zfb)
