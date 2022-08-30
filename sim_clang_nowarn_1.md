# `sim`: Remove redundant self assignment statements

*   Branch: [`sim-clang-nowarn-1`](https://github.com/a4lg/binutils-gdb/tree/sim-clang-nowarn-1)
*   Tracking PR: [#39 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/39)
*   Mailing List:
    *   Not yet

# Issue Solved

Some self-assignments caused building Binutils with Clang to fail.

This commit removes such self-assignments.
