# GAS: Mapping symbol with ISA string whenever non-default architecture is used

*   Status: WITHDRAWN  
    (Nelson will fix the issue)
*   Branch: [`riscv-gas-mapping-syms-fix-segemit`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-gas-mapping-syms-fix-segemit)
*   Tracking PR: [#81 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/81)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-October/123972.html) (2022-10-28)

# Issue Solved

GAS incorrectly emits instruction mapping symbols without ISA string if no segments use two or more architectures simultaneously.

If no segments use two or more architectures (using `.option` directives), `need_arch_map_symbol` is not set to true, making `riscv_check_mapping_symbols` function to replace segment's mapping symbols (`$x+arch`) with `$x`.

This easily occurs when a segment (section) is surrounded by `.option push` / `pop`.
In this example, even when a non-default architecture is used by the program, `$x+arch` mapping symbol emission is suppressed unless the architecture is changed **during** a section so that two instructions in one section use the different architecture.

This commit renames `need_arch_map_symbol` to `arch_changed_in_seg` to reflect the actual role and suppresses `$x+arch` mapping symbol emission only if this variable is `false` (as before) **and** the section's architecture is the same as the default one (to be written as an ELF attribute).
