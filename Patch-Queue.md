For works in the past, see [Patches Processed](./Patches-Processed).

# Intended for Binutils 2.41 / GDB 14

## Approved but Pending for Other Reasons

*   [Extension: Multiple extensions from RISC-V Profiles](./riscv_profile_exts) (Platform property/capability portion)

## Submitted

*   [Fix: Make T-Head testing pattern more generic](./riscv_test_refine_thead_imm)
*   [Disassembler: Core reorganization for Optimization (Batch 1)](./riscv_dis_opt1_req_reorganize)
*   [Disassembler: Add overridable `priv-spec` and `arch` options](./riscv_dis_arch_priv_spec)
*   [Disassembler: Core Optimization 1-1 (Hash table and Caching)](./riscv_dis_opt1_1_hashtable_and_caching)
*   [Disassembler: Core Optimization 1-2 (Mapping symbols)](./riscv_dis_opt1_2_mapping)
*   [Disassembler: Support special (non-standard) encodings (widening FP ops)](./riscv_dis_support_special_encodings_1)
*   [RISC-V: Test refinements (Batch 1)](./riscv_test_refine_1)
*   [RISC-V: Add `INSN_DREF` to memory read/write instructions](./riscv_opcode_dref)
*   [Cleaning: Opcode Tidying (Batch 1)](./riscv_opcode_tidying_1)
*   [Cleaning: Allocate "Various" Operand Type](./riscv_opcode_tidying_operand_various)
*   [Cleaning: Logic for State Enable extensions](./riscv_ext_refine_stateen) (remaining: 1 of 2)
*   [`gdb`: Regenerate certain files using the maintainer mode (January 2023)](./gdb_regen_artifacts_202301) (`gdbsupport`/`gnulib` part)
*   [`sim`: Move `getopt` checking inside `SIM_AC_PLATFORM`](./sim_move_getopt_checking)

## Submitted (may withdraw or redesign significantly)

*   [RISC-V: `Zfinx`-related fixes (2)](./riscv_float_combined_2)
*   [RISC-V: Implement common register pair framework](./riscv_common_regpair)
*   [RISC-V: Implement extension variants](./riscv_insn_ext_variants)
*   [Clang: Suppress warnings if built with Clang (`sim` and `gdb`, big batch 1)](./clang_nowarn_1)

## Queued

*   Waiting for Some Prerequisites: [Disassembler: Implement "generic subsets"](./riscv_dis_generics)
*   Waiting for Some Prerequisites: [Disassembler: `RV32E` support](./riscv_dis_rv32e)
*   [Cleaning: BFD Tidying (Batch 1)](./riscv_bfd_tidying_1)
*   [Cleaning and Optimization: Linker Relaxation Passes](./riscv_bfd_tidying_2)

# Proposed

*   Waiting for Some Prerequisites: [Disassembler: Print data using `.dword` on RV64](./riscv_dis_data_large)
*   [Disassembler: Check shift amount against XLEN (Idea 2)](./riscv_dis_shift_xlen_2)

# Unratified (wait to be frozen)

*   [Extension: `Zihintntl`](./riscv_zihintntl) (Non Temporal Locality Hint)
*   [Draft Extension: `P`](./riscv_p_ext) (Packed SIMD)
*   [Draft Extension: `Zicntr` and `Zihpm`](./riscv_zicntr_zihpm) (Hardware Performance Counters)
*   [Draft Extension: `ZiCond`](./riscv_zicond) (Conditional Operations)
*   [Draft Extension: `Zisslpcfi`](./riscv_zisslpcfi) (CFI: Shadow Stacks and Landing Pads)
*   [Draft Extension: `Zfa`](./riscv_zfa) (Misc. Basic scalar FP)
*   [Draft Extension: `Zjpm`](./riscv_zjpm) (Pointer masking)
*   [Draft Extension: `Smclic` and other CLIC extensions](./riscv_smclic) (Core Local Interrupt Controller)
*   [Draft Extension: `Smrnmi`](./riscv_smrnmi) (Resumable NMI)
*   [Draft Extension: `Sscdeleg`](./riscv_sscdeleg) (Supervisor Counter Delegation)
*   [Draft Extension: `Ssecorrupt`](./riscv_ssecorrupt) (RAS Exceptions and Interrupts)
*   [Draft Extension: `Sspmp`](./riscv_sspmp) (SPMP - Supervisor-mode PMP)
*   [Draft Extension: `Svadu`](./riscv_svadu) (Hardware Updating of PTE A/D Bits)
