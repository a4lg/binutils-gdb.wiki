For ongoing work, see [Patch Queue](./Patch-Queue).

For withdrawn / combined works, see [Patch Withdrawn](./Patches-Withdrawn).

# For Binutils 2.39

## Merged

*   [QUICK fix on Li's `Zhinx` implementation](./riscv_zhinx_quick_fix) (all functional part)
*   [Combined floating point enhancements](./riscv_float_combined) (only partially)
*   [Extension: Privileged Arch 1.12 and More CSRs](./riscv_priv_arch_1.12_csrs) (only Privileged Architecture 1.12 CSRs are merged)
*   [Extension: `Smstateen`, `Sscofpmf` and `Sstc` CSRs](./riscv_s_exts_csrs) (with additional CSR feature gate handling)
*   [Extension: `Zicbom`, `Zicbop` and `Zicboz`](./riscv_CMOs_with_paren)
*   [Extension: version of `Zihintpause`](./riscv_zihintpause_ver)
*   [Extension Handling: Fix canonical extension order (`K` and `J`)](./riscv_ext_order_kj)
*   [Extension Handling: Canonical ordering of `H`](./riscv_h_canonical)
*   [Fix: Fix mask for some `fcvt` instructions](./riscv_fix_fcvt_mask)
*   [Fix: Make ISA parser stricter (with code clarity improvement)](./riscv_isa_parser_stricter) (strict parser was based on my misunderstandings but small optimization is merged)
*   [Fix: Remove RV128-only `fmv` instructions](./riscv_fmv_rv128)
*   [Fix: `RV32Q` conflict no longer exists](./riscv_ext_rv32q_fix)
*   [I18N: Consistency Fix (June 2022)](./i18n_202206_1) (RISC-V portion)
*   [I18N: Enablement on error messages (required extension names)](./riscv_ext_i18n_prepare)

## Rejected

*   [Fix: Make ISA parser stricter (with code clarity improvement)](./riscv_isa_parser_stricter) (main portion is rejected because it was based on my misunderstandings)

# For Binutils 2.40

## Merged

*   [Disassembler: Fix address printer](./riscv_dis_fix_addr) (non-tidying part merged)
*   [Disassembler: Fix types and styles](./riscv_dis_printf_styles_and_types_1)
*   [Disassembler: Tidying for Optimization (Batch 1)](./riscv_dis_opt1_req_tidying)
*   [Extension: `Zmmul`](./riscv_zmmul)
*   [Extension: Multiple extensions from RISC-V Profiles](./riscv_profile_exts) (`Ssstateen` portion)
*   [Fix: Set ELF flag of `Ztso` on `.option arch`](./riscv_ztso_minor_fix)
*   [Fix: `riscv_set_tso` declaration](./riscv_ztso_minor_fix_2)
*   [Fix: stack-based buffer overflow caused by `riscv_insn_length` change](./riscv_dis_print_insn_buf) (Binutils part)
*   [Fix: Build failure on RISC-V mapping symbol handling with GCC 12](./riscv_gas_mapping_syms_failure_1)
*   [Fix: `RV32EF` conflict no longer exists](./riscv_ext_rv32ef_fix)
*   [Linker: Allow merging `H` extension](./riscv_ld_merge_h_ext)
*   [RISC-V: Fix CSR accessibility on vector](./riscv_fix_csr_access_on_vector) (without some tests)
*   [RISC-V: Add privileged extensions without instructions/CSRs](./riscv_priv_ext_without_insn_or_csrs)
*   [RISC-V: Workaround for CSR implications to the Privileged Architecture](./riscv_fix_csr_imply_on_priv)
*   [RISC-V: `Zfinx`-related fixes (1)](./riscv_float_combined_1)
*   [RISC-V: Better support for long instructions (`64 < x <= 176 [bits]`)](./riscv_long_insn_1)
*   [psABI: Add testcase for DWARF register numbers](./riscv_psabi_dwarf_reg_tests)
*   [psABI: Assign DWARF register numbers to vector registers](./riscv_psabi_dwarf_vector_regs)
*   [GAS: Add `OP_V` to `.insn` directive](./riscv_gas_insn_opv)
*   [GAS: Improve "bits undefined" diagnostics](./riscv_gas_diag_unused_bits)
*   [GAS: Fix a broken testcase (2022-08-05)](./gas_fix_testcase_20220805)
*   [I18N: Consistency Fix (June 2022)](./i18n_202206_1) (Mach-O portion)
*   [Cleaning: Move RISC-V supervisor instructions after all unprivileged ones](./riscv_opcode_tidying_csr_1)
*   [Cleaning: Opcode Tidying - Operands (Batch 1)](./riscv_opcode_tidying_operands_1)
*   [Cleaning: Opcode Tidying (Hints)](./riscv_opcode_tidying_hints_1)
*   [Cleaning: Move certain Arrays](./riscv_opcode_tidying_move_arrays)
*   [Cleaning: Logic for State Enable extensions](./riscv_ext_refine_stateen) (merged: 1 of 2)
*   [Clang: Stop using `-Wstack-usage=262144` when built with Clang](./clang_nowarn_wstack_usage_262144)
*   [Clang: Remove/mark unused variables (`bfd`, `binutils` and `gas`)](./clang_nowarn_bfd_mark_unused)
*   [Clang: Suppress warnings if built with Clang (`gold`)](./clang_nowarn_gold_suppress_bison)
*   [Clang: Suppress warnings if built with Clang (`gdb`)](./clang_nowarn_gdb_generic_failures)
*   [`configure`: Pass `CPPFLAGS_FOR_BUILD` to subdirectories](./config_pass_vars_to_children_1)
*   [Cleaning: Remove unused substitution (`binutils`, `@PROGRAM@`)](./binutils_remove_unused_subst)
*   [`gdb`, `opcodes`: Add non-enum disassembler options](./gdb_opcodes_add_nonenum_disasm_opts) (pushed as a new committer)

## Rejected

*   [Fix: Declare `getopt` function on older GNU libc](./include_getopt_fix_on_old_glibc)  
    (short-term fix is submitted as [`sim`: Use `getopt_long` instead of `getopt`](./sim_use_getopt_long))

# For GDB 13

## Merged

*   [Fix: stack-based buffer overflow caused by `riscv_insn_length` change](./riscv_dis_print_insn_buf) (GDB part)
*   [`sim`: Update mailing list address](./sim_fix_ml)
*   [`sim`: Use `getopt_long` instead of `getopt`](./sim_use_getopt_long)
*   [`sim/riscv`: Complete tidying up with SBREAK](./sim_riscv_tidying_ebreak)
*   [`sim/riscv`: Fix RISC-V multiply instructions on simulator](./sim_riscv_zmmul)
*   [`sim/moxie`: Add custom directory stamp rule](./sim_moxie_custom_dirstamp)
*   [`gdb`, `opcodes`: Add non-enum disassembler options](./gdb_opcodes_add_nonenum_disasm_opts) (GDB part pushed as a committer)
*   [`gdbsupport`: Fix `config.status` dependency](./gdbsupport_fix_config_status_dep)
*   [Clang: Suppress some general warnings if built with Clang (`gdb`)](./clang_nowarn_gdb_generic_failures)
*   [Clang: Suppress warnings if built with Clang (`sim`)](./clang_nowarn_sim_common)
*   [Clang: Suppress warnings if built with Clang (`sim`: printf-like functions)](./clang_nowarn_sim_attr_printf)
*   [Clang: Suppress warnings if built with Clang (`sim` and `gdb`, big batch 1)](./clang_nowarn_1) (5 patches upstreamed)
*   [GCC: Define macro to disable `-Wdeprecated-declarations`](./gcc_nowarn_deprecated_decl)
*   [`gdb/xcoffread`: Remove unused `extra_lines` variable](./clang_nowarn_gdb_remove_unused_1)
*   [Cleaning: Remove unused substitution (`sim`, `@CXXFLAGS@`)](./sim_config_remove_unused_subst)

## Rejected

*   [Disassembler: Optimization: Cache per-BFD disassembler](./riscv_dis_opt2_gdb_cache)  
    (Preparing second proposal)

# For Binutils 2.41

## Merged

*   [Extension: `Zvkt`](./riscv_zvkt) (Vector Data-Independent Execution Latency; after release branching)
*   [Cleaning and Optimization: Linker Relaxation Passes](./riscv_bfd_tidying_2)
*   [Cleaning: Allocate "Various" Operand Type](./riscv_opcode_tidying_operand_various)  
    (as a part of others' upstream `Zfa` work)

# For GDB 14

## Merged

*   [`gdb`: Regenerate certain files using the maintainer mode (January 2023)](./gdb_regen_artifacts_202301) (`sim` part)
*   [`sim`: Move `getopt` checking inside `SIM_AC_PLATFORM`](./sim_move_getopt_checking)
*   [Fix: Stub VLEN support on GDB (1)](./gdb_riscv_stub_vlen_1)

# For Binutils 2.42

## Merged

*   [ISA: ratified RV32E and RV64E](./riscv_rve) (Binutils Part)
*   [Extension: `Zihintntl`](./riscv_zihintntl) (Non Temporal Locality Hint)
*   [Extension: Code size reduction version 1.0.4-1](./riscv_zc_1.0.4_1_fixes)
*   [Extension: Version of `Ztso`](./riscv_ztso_ver)
*   [Extension: Remove non-existing `Zve32d`](./riscv_zve32d)
*   [Extension: Implication from `Zve32x` to `Zicsr`](./riscv_zve32x_imply_zicsr)
*   [Extension: `Zvfh` and `Zvfhmin`](./riscv_zvfh) (Vector FP16 Operations)
*   [Extension: `Zvkt`](./riscv_zvkt) (Vector Data-Independent Execution Latency)
*   [Extension: `Smcntrpmf`](./riscv_smcntrpmf) (Cycle and Instret Privilege Mode Filtering)
*   [Extension: `Svadu`](./riscv_svadu) (Hardware Updating of PTE A/D Bits)
*   [Extension: Make `XVentanaCondOps` instructions RV64-only](./riscv_ext_xventanacondops_xlen)
*   [Fix: Add conflicting combination `E` and `H`](./riscv_ext_rve_h_fix)
*   [Fix: Opcode entries of `vmsge{,u}.vx`](./riscv_opcode_fix_vmsge_vx)
*   [Fix: Make T-Head testing pattern more generic](./riscv_test_refine_thead_imm)
*   [Fix: Make `fli.h` also available to `Zfa` + `Zvfh`](./riscv_zfa_fli_h_req)
*   [Cleaning: Remove semicolons from `DECLARE_INSN` entries](./riscv_opcode_tidying_insn_semicolon)
*   [GAS: Enable RVC when `Zca` is enabled via `.option arch`](./riscv_gas_option_arch_zca)
*   ...and [4 commits to fix typos](./typo)
