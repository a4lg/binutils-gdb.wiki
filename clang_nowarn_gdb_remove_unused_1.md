# `gdb/xcoffread`: Remove unused `extra_lines` variable

*   Status: Merged for GDB 13.1
*   Branch: [`clang-nowarn-gdb-remove-unused-1`](https://github.com/a4lg/binutils-gdb/tree/old/clang-nowarn-gdb-remove-unused-1)
*   Tracking PR: [#59 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/59)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/gdb-patches/2022-September/192100.html) (2022-09-25)

# Issue Solved

Clang generates a warning if there is a variable that is set but not used otherwise (`-Wunused-but-set-variable`).
On the default configuration, it causes a build failure (unless `--disable-werror` is specified).

The only `extra_lines` use in `arrange_linetable` function is removed on the [commit `558802e4d1c5`](https://sourceware.org/git/?p=binutils-gdb.git;a=commitdiff;h=558802e4d1c5dcbd0df7d2c6ef62a6deac247a2f) ("`gdb`: change `subfile::line_vector` to an `std::vector`").
So, this variable should be removed to prevent a build failure.
