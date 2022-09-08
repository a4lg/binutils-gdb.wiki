For works in the past, see [Patches Processed](./Patches-Processed).

# Intended for Binutils 2.40 / GDB next

## Submitted

*   [Combined floating point enhancements](./riscv_float_combined)
*   [`sim/riscv`: Fix RISC-V multiply instructions on simulator](./sim_riscv_zmmul)
*   [RISC-V: Support mapping symbols with ISA string](./riscv_mapping_sym_with_arch)
*   [RISC-V: Fix CSR accessibility and implications](./riscv_fix_csr_access_and_imply)
*   [RISC-V: Fix CSR accessibility on vector](./riscv_fix_csr_access_on_vector)
*   [psABI: Assign DWARF register numbers to vector registers](./riscv_psabi_dwarf_vector_regs)
*   [Disassembler: Make some instruction non-aliases](./riscv_dis_nonalias)
*   [Disassembler: Fix types and styles](./riscv_dis_printf_styles_and_types_1)
*   [Disassembler: Check shift amount against XLEN (Idea 2)](./riscv_dis_shift_xlen_2)
*   [GAS: Improve "bits undefined" diagnostics](./riscv_gas_diag_unused_bits)
*   [Cleaning: Opcode Tidying (Batch 1)](./riscv_opcode_tidying_1)
*   [Cleaning: Opcode Tidying - Operands (Batch 1)](./riscv_opcode_tidying_operands_1)
*   [`sim/testsuite`: Trim extra path from arch](./sim_trim_path_from_arch)
*   [`gdbsupport`: Fix `config.status` dependency](./gdbsupport_fix_config_status_dep)

## Queued

*   [GAS: Use `bool` on `riscv_set_options` members](./riscv_gas_use_bool_set_options)
*   Waiting for Some Prerequisites: [Disassembler: `RV32E` support](./riscv_dis_rv32e)
*   Waiting for Some Prerequisites: [Disassembler: Add overridable `priv-spec` and `arch` options](./riscv_dis_arch_priv_spec)
*   Waiting for Some Prerequisites: [Disassembler: Implement "generic subsets"](./riscv_dis_generics)
*   Waiting for Resolution of Some Conflicts: [Disassembler: Support special (non-standard) encodings](./riscv_dis_support_special_encodings)

# Proposed

*   Waiting for Some Prerequisites: [Disassembler: Print data using `.dword` on RV64](./riscv_dis_data_large)

# Unratified (wait to be frozen)

*   [Extension: `Zihintntl`](./riscv_zihintntl)
*   [Draft Extension: `Smrnmi`](./riscv_smrnmi) (Resumable NMI)
*   [Draft Extension: `Zfb`](./riscv_zfb)
