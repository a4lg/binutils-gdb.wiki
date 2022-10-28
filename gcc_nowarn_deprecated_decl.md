# GCC: Define macro to disable `-Wdeprecated-declarations`

*   Status: Merged for GDB 13.1
*   Branch: [`gcc-nowarn-deprecated-decl`](https://github.com/a4lg/binutils-gdb/tree/old/gcc-nowarn-deprecated-decl)
*   Tracking PR: [#79 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/79)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-October/123927.html) (2022-10-27)

# Feature Summary

A macro to disable `-Wdeprecated-declarations` warning option, `DIAGNOSTIC_IGNORE_DEPRECATED_DECLARATIONS` is available but only on Clang.

Because this warning option is available on GCC (3.4.0 or later) so we define this macro also for GCC.
