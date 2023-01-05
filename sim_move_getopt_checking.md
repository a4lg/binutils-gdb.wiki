# `sim`: Move `getopt` checking inside `SIM_AC_PLATFORM`

*   Status: Merged for GDB 14 (with a slight modification to reflect Mike's comment)
*   Branch: [`sim-move-getopt-checking`](https://github.com/a4lg/binutils-gdb/tree/old/sim-move-getopt-checking)
*   Tracking PR: [#100 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/100)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/gdb-patches/2023-January/195294.html) (2023-01-04)

# Based On

This is a follow-up for:
*   [Clang: Suppress warnings if built with Clang (`sim`)](./clang_nowarn_sim_common)

# Issue Solved

Mike pointed out that we should move `getopt` checking logic into `SIM_AC_PLATFORM` and that's exactly what this commit does.
