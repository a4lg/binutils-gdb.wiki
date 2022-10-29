# Clang: Suppress warnings if built with Clang (`sim` and `gdb`, big batch 1)

*   Status: 5 commits upstreamed
*   Branch: [`clang-nowarn-1`](https://github.com/a4lg/binutils-gdb/tree/clang-nowarn-1)
*   Tracking PR: [#77 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/77)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/gdb-patches/2022-October/192853.html) (2022-10-20)

# Feature Description

It contains all patches (as far as I tested) to build Binutils + GDB (all-arch configuration) with Clang without disabling `-Werror`.
