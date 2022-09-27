For works in the past, see [Patches Processed](./Patches-Processed).

# Intended for Binutils 2.40 / GDB 13.1

## Submitted

*   [RISC-V: `Zfinx`-related fixes (1)](./riscv_float_combined_1)
*   [RISC-V: `Zfinx`-related fixes (2)](./riscv_float_combined_2)
*   [Fix: `RV32EF` conflict no longer exists](./riscv_ext_rv32ef_fix)
*   [`sim/riscv`: Fix RISC-V multiply instructions on simulator](./sim_riscv_zmmul)
*   [RISC-V: Support mapping symbols with ISA string](./riscv_mapping_sym_with_arch)
*   [RISC-V: Workaround for CSR implications to the Privileged Architecture](./riscv_fix_csr_imply_on_priv)
*   [RISC-V: Add privileged extensions without instructions/CSRs](./riscv_priv_ext_without_insn_or_csrs)
*   [RISC-V: Implement common register pair framework](./riscv_common_regpair)
*   [psABI: Add testcase for DWARF register numbers](./riscv_psabi_dwarf_reg_tests)
*   [psABI: Assign DWARF register numbers to vector registers](./riscv_psabi_dwarf_vector_regs)
*   [Disassembler: Make some instruction non-aliases](./riscv_dis_nonalias)
*   [Disassembler: Fix types and styles](./riscv_dis_printf_styles_and_types_1)
*   [Disassembler: Check shift amount against XLEN (Idea 2)](./riscv_dis_shift_xlen_2)
*   [GAS: Improve "bits undefined" diagnostics](./riscv_gas_diag_unused_bits)
*   [GAS Testsuite: Use real extension names (`B`/`K`)](./riscv_use_real_ext_names_on_testcases)
*   [Cleaning: Opcode Tidying (Batch 1)](./riscv_opcode_tidying_1)
*   [`sim/testsuite`: Trim extra path from arch](./sim_trim_path_from_arch)
*   [`sim/moxie`: Add custom directory stamp rule](./sim_moxie_custom_dirstamp)
*   [Clang: Suppress warnings if built with Clang (`sim`)](./clang_nowarn_sim_common)
*   [Clang: Suppress warnings if built with Clang (`sim`: printf-like functions)](./clang_nowarn_sim_attr_printf)
*   [Clang: Suppress warnings if built with Clang (`gdb`)](./clang_nowarn_gdb_generic_failures)
*   [`gdb/xcoffread`: Remove unused `extra_lines` variable](./clang_nowarn_gdb_remove_unused_1)

## Queued

*   Waiting for Some Prerequisites: [Disassembler: `RV32E` support](./riscv_dis_rv32e)
*   Waiting for Some Prerequisites: [Disassembler: Add overridable `priv-spec` and `arch` options](./riscv_dis_arch_priv_spec)
*   Waiting for Some Prerequisites: [Disassembler: Implement "generic subsets"](./riscv_dis_generics)
*   Waiting for Resolution of Some Conflicts: [Disassembler: Support special (non-standard) encodings](./riscv_dis_support_special_encodings)

# Proposed

*   Waiting for Some Prerequisites: [Disassembler: Print data using `.dword` on RV64](./riscv_dis_data_large)

# Unratified (wait to be frozen)

*   [Extension: `Zihintntl`](./riscv_zihintntl)
*   [Draft Extension: `Smrnmi`](./riscv_smrnmi) (Resumable NMI)
*   [Draft Extension: `Zfa`](./riscv_zfa)
