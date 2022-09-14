# Clang: Stop using `-Wstack-usage=262144` when built with Clang

*   Status: Merged for Binutils 2.40
*   Branch: [`clang-nowarn-wstack-usage-262144`](https://github.com/a4lg/binutils-gdb/tree/old/clang-nowarn-wstack-usage-262144)
*   Tracking PR: [#51 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/51)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-September/122817.html) (2022-09-13)

# Issue Solved

Some components of GNU Binutils will pass `-Wstack-usage=262144` when `GCC >= 5.0` is detected.
However, Clang does not support `-Wstack-usage`, despite that related configuration part in `bfd/warning.m4` handles the latest Clang as `GCC >= 5.0`.

The option `-Wstack-usage` was ignored when the first version of Clang is released but even this _ignoring_ behavior is removed before Clang 4.0.0.
So, if we give Clang `-Wstack-usage=262144`, it generates a warning, making the build failure.

With this patchset, GNU Binutils no longer appends `-Wstack-usage=262144` if the compiler is identified as Clang (when `__clang__` is defined).

I also regenerated related `configure` scripts with maintainer mode.
