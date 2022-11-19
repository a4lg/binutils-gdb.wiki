For ongoing work, see [Patch Queue](./Patch-Queue).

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
*   [RISC-V: Fix CSR accessibility on vector](./riscv_fix_csr_access_on_vector) (without some tests)
*   [RISC-V: Add privileged extensions without instructions/CSRs](./riscv_priv_ext_without_insn_or_csrs)
*   [RISC-V: Workaround for CSR implications to the Privileged Architecture](./riscv_fix_csr_imply_on_priv)
*   [RISC-V: `Zfinx`-related fixes (1)](./riscv_float_combined_1)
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

## Withdrawn / Combined with Another

*   [Disassembler: Fix `zip` / `unzip` on disassembler](./riscv_dis_rv32_zip)  
    (superseded by [Disassembler: Make some instruction non-aliases](./riscv_dis_nonalias))
*   [Disassembler: Rounding mode on widening instructions](./riscv_dis_float_rounding_widening)  
    (superseded by [Disassembler: Support special (non-standard) encodings](./riscv_dis_support_special_encodings))
*   [Disassembler: Use `xlen` on `ADDIW` address sequence](./riscv_dis_use_xlen_on_addr_addiw)  
    (superseded by [Disassembler: Core improvements and optimizations (batch 1)](./riscv_dis_opts_batch_1))
*   [Disassembler: Use faster hash table](./riscv_dis_opts_hashtable)  
    (superseded by [Disassembler: Core improvements and optimizations (batch 1)](./riscv_dis_opts_batch_1))
*   [Disassembler: Minor optimizations (batch 1)](./riscv_dis_opts_minor_1)  
    (superseded by [Disassembler: Core improvements and optimizations (batch 1)](./riscv_dis_opts_batch_1))
*   [Disassembler: Cache instruction class support](./riscv_dis_opts_cache_support)  
    (superseded by [Disassembler: Core improvements and optimizations (batch 1)](./riscv_dis_opts_batch_1))
*   [Disassembler: Add `arch` disassembler option](./riscv_dis_arch)  
    (superseded by [Disassembler: Add overridable `priv-spec` and `arch` options](./riscv_dis_arch_priv_spec))
*   [Disassembler: Make ELF `priv-spec` overridable](./riscv_dis_priv_spec)  
    (superseded by [Disassembler: Add overridable `priv-spec` and `arch` options](./riscv_dis_arch_priv_spec))
*   [Disassembler: Check shift amount against XLEN (Idea 1)](./riscv_dis_shift_xlen)  
    (withdrawn and superseded by [Disassembler: Check shift amount against XLEN (Idea 2)](./riscv_dis_shift_xlen_2))
*   [Disassembler: Fix `printf` types on `riscv-dis.c`](./riscv_dis_printf_types)  
    (superseded by [Disassembler: Fix types and styles](./riscv_dis_printf_styles_and_types_1))
*   [Disassembler: Core improvements and optimizations (batch 1)](./riscv_dis_opts_batch_1)  
    (superseded by [Disassembler: Core Optimization 1-1 (Hash table and Caching)](./riscv_dis_opt1_1_hashtable_and_caching))
*   [Disassembler: Core improvements and optimizations (batch 2)](./riscv_dis_opts_batch_2)  
    (superseded by [Disassembler: Core Optimization 1-2 (Mapping symbols)](./riscv_dis_opt1_2_mapping))
*   [RISC-V: Fix CSR accessibility and implications](./riscv_fix_csr_access_and_imply)  
    (as it contains multiple discussions, we must split it)
*   [Combined floating point enhancements](./riscv_float_combined)  
    (superseded by [RISC-V: `Zfinx`-related fixes (1)](./riscv_float_combined_1) and ongoing changes)
*   [Disassembler: Make some instruction non-aliases](./riscv_dis_nonalias)  
    (Jan upstreamed roughly equivalent patch)
*   [`sim/testsuite`: Trim extra path from arch](./sim_trim_path_from_arch)  
    (Mike Frysinger fixed the bug with different approach)
*   [RISC-V: Support mapping symbols with ISA string](./riscv_mapping_sym_with_arch)  
    (implemented by Nelson)
*   [GAS: Mapping symbol with ISA string whenever non-default architecture is used](./riscv_gas_mapping_syms_fix_segemit)  
    (Some clarification is required and Nelson will fix at least the assembler side)
*   [Disassembler: Support special (non-standard) encodings](./riscv_dis_support_special_encodings)  
    (will be superseded by multiple patchsets)
*   [GAS Testsuite: Use real extension names (`B` / `K`)](./riscv_use_real_ext_names_on_testcases)  
    (will be superseded by another testing patchset)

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

# Target Version Undetermined

## Withdrawn

*   [Draft Extension: `Zfb`](./riscv_zfb)  
    (withdrawn because of additional instructions and rename from `Zfb` to `Zfa` but kept for educational purposes)
