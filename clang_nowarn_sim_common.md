# Clang: Suppress warnings if built with Clang (`sim`)

*   Status: Merged for GDB 13.1
*   Branch: [`clang-nowarn-sim-common`](https://github.com/a4lg/binutils-gdb/tree/old/clang-nowarn-sim-common)
*   Tracking PR: [#52 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/52)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/gdb-patches/2022-September/191814.html) (2022-09-13)
    *   [PATCH v2](https://sourceware.org/pipermail/gdb-patches/2022-September/192102.html) (2022-09-25)
    *   [PATCH v3](https://sourceware.org/pipermail/gdb-patches/2022-October/192409.html) (2022-10-06)

# Issue Solved

This patchset contains five minor fixes to the files under `sim` and `sim/common`.

Each contains minor fixes to suppress Clang warnings and detailed in the each commit.
