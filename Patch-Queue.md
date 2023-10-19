For works in the past, see [Patches Processed](./Patches-Processed).

# Intended for Binutils 2.42 / GDB 15

## Approved but Pending for Other Reasons

*   [Extension: Multiple extensions from RISC-V Profiles](./riscv_profile_exts) (Platform property/capability portion)

## Submitted

*   [ISA: ratified RV32E and RV64E](./riscv_rve) (GDB Part)
*   [Extension: Version of `Zfa`](./riscv_zfa_ratified)
*   [Extension: Complex implications](./riscv_ext_imply_complex) (such like `C` + `F` or `D`)
*   [Extension: `Zicntr` and `Zihpm`](./riscv_zicntr_zihpm) (Hardware Performance Counters)
*   [Extension: `Zce`](./riscv_zce) (Compressed instruction superset for embedded systems)
*   [Extension: `Smcsrind` and `Sscsrind`](./riscv_smcsrind_sscsrind) (Indirect CSR Access)
*   [Disassembler: Core reorganization for Optimization (Batch 1)](./riscv_dis_opt1_req_reorganize)
*   [Disassembler: Add overridable `priv-spec` and `arch` options](./riscv_dis_arch_priv_spec)
*   [Disassembler: Core Optimization 1-1 (Hash table and Caching)](./riscv_dis_opt1_1_hashtable_and_caching)
*   [Disassembler: Core Optimization 1-2 (Mapping symbols)](./riscv_dis_opt1_2_mapping)
*   [Disassembler: Support special (non-standard) encodings (widening FP ops)](./riscv_dis_support_special_encodings_1)
*   [RISC-V: Test refinements (Batch 1)](./riscv_test_refine_1)
*   [RISC-V: Add `INSN_DREF` to memory read/write instructions](./riscv_opcode_dref)
*   [GAS: Add `OP_P` to `.insn` directive](./riscv_gas_insn_opp)
*   [Cleaning: Opcode Tidying (Batch 1)](./riscv_opcode_tidying_1)
*   [Cleaning: Logic for State Enable extensions](./riscv_ext_refine_stateen) (remaining: 1 of 2)
*   [Cleaning: Remove semicolons from `DECLARE_INSN` entries](./riscv_opcode_tidying_insn_semicolon)
*   [Linker: Preparation for more generic linker relaxation (Batch 1)](./riscv_linker_relax_1)
*   [Linker: Strict relocation handling](./riscv_linker_reloc_strict_1)
*   [Fix: Minor improvements to mapping symbol handling with dot suffix](./riscv_mapping_sym_dot_handling)

## Submitted (may withdraw or redesign significantly)

*   [RISC-V: `Zfinx`-related fixes (2)](./riscv_float_combined_2)
*   [RISC-V: Implement common register pair framework](./riscv_common_regpair)
*   [RISC-V: Implement extension variants](./riscv_insn_ext_variants)
*   [Clang: Suppress warnings if built with Clang (`sim` and `gdb`, big batch 1)](./clang_nowarn_1)

## Queued

*   Waiting for Some Prerequisites: [Disassembler: Implement "generic subsets"](./riscv_dis_generics)
*   Waiting for Some Prerequisites: [Disassembler: `RV32E` / `RV64E` support](./riscv_dis_rv32e)
*   [Cleaning: BFD Tidying (Batch 1)](./riscv_bfd_tidying_1)
*   [Extension: `Zacas`](./riscv_zacas) (Atomic CAS)
*   [Extension: `Zabha`](./riscv_zabha) (Subword AMOs)

# Proposed

*   Waiting for Some Prerequisites: [Disassembler: Print data using `.dword` on RV64](./riscv_dis_data_large)
*   [Disassembler: Check shift amount against XLEN (Idea 2)](./riscv_dis_shift_xlen_2)

# Unratified (wait to be frozen)

*   [Draft Extension: `Zicfiss` and `Zicfilp`](./riscv_zicfiss_zicfilp) (Control Flow Integrity)
*   [Draft Extension: `Zimop` and `Zcmop`](./riscv_zimop_zcmop) ("May Be Ops")
*   [Draft Extension: `Zfbfmin`, `Zvfbfmin` and `Zvfbfwma`](./riscv_bfloat16) (BFloat16)
*   [Draft Extension: `Ssnjpm`, `Smnjpm` and `Smmjpm`](./riscv_pointer_masking) (Pointer masking)
*   [Draft Extension: `Smcdeleg` and `Ssccfg`](./riscv_smcdeleg_ssccfg) (Supervisor Counter Delegation)
*   [Draft Extension: `Smclic` and other CLIC extensions](./riscv_smclic) (Core Local Interrupt Controller)
*   [Draft Extension: `Smrnmi`](./riscv_smrnmi) (Resumable NMI)
*   [Draft Extension: `Sspmp`](./riscv_sspmp) (SPMP - Supervisor-mode PMP)
*   [Draft Extension: `Ssqosid`](./riscv_ssqosid) (Capacity and Bandwidth Controller QoS Register Interface)

# Unratified (and to be changed significantly)

*   [Draft Extension: `P`](./riscv_p_ext) (Packed SIMD)
