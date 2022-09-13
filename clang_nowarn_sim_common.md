# Clang: Suppress warnings if built with Clang (`sim/common`)

*   Branch: [`clang-nowarn-sim-common`](https://github.com/a4lg/binutils-gdb/tree/clang-nowarn-sim-common)
*   Tracking PR: [#52 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/52)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/gdb-patches/2022-September/191814.html) (2022-09-13)

# Issue Solved

This patchset contains four minor fixes to the files under `sim/common`.

Each contains minor fixes to suppress Clang warnings.  Especially, adding `ATTRIBUTE_PRINTF` (`PATCH 1/4`) is important for better static analysis, even from GNU toolchain side.
