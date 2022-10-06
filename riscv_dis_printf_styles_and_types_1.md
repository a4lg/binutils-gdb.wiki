# Disassembler: Fix types and styles

*   Status: Merged for Binutils 2.40
*   Branch: [`riscv-dis-printf-styles-and-types-1`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-dis-printf-styles-and-types-1)
*   Tracking PR: [#32 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/32)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-August/122172.html) (2022-08-03)
    *   [PATCH v2](https://sourceware.org/pipermail/binutils/2022-September/123090.html) (2022-09-26)
    *   [PATCH v3](https://sourceware.org/pipermail/binutils/2022-October/123274.html) (2022-10-03)

# Conflicts With

*   Pending (RFC): [Disassembler: Check shift amount against XLEN (Idea 2)](./riscv_dis_shift_xlen_2)  
    It also touches the same location.

# Issues Solved / Feature Summary

This patchset fixes typing and styling error on the RISC-V disassembler.

## Styling

*   Print real immediates with the `immediate` style (`PATCH 1/6`)
*   Print comma and tabs with the `text` style (`PATCH 4/6`)
*   Print T-Head literal operand with the `immediate` style (`PATCH 6/6`)

## Typing on `printf`

*   Fix wrong type for `%x` format specifier (`PATCH 2/6`)
*   Fix minor but various typing issues on T-Head immediates (`PATCH 5/6`)

## Small Optimization

*   Use smallest portable types possible to print (`PATCH 3/6`)
