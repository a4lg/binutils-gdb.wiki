# Clang: Remove/mark unused variables (`bfd`, `binutils` and `gas`)

*   Status: Merged for Binutils 2.40
*   Branch: [`clang-nowarn-bfd-mark-unused`](https://github.com/a4lg/binutils-gdb/tree/old/clang-nowarn-bfd-mark-unused)
*   Tracking PR: [#53 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/53)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-September/122865.html) (2022-09-15)
    *   [PATCH v2 (with incorrect subject line)](https://sourceware.org/pipermail/binutils/2022-September/122873.html) (2022-09-15)
    *   [PATCH v3](https://sourceware.org/pipermail/binutils/2022-September/122888.html) (2022-09-15)

# Issue Solved

Clang generates a warning on "written but not read thereafter" varibles (`-Wset-but-unused-variable`), making the build failure.

We could just remove practically unused variables but instead I chose to keep some of them but with `ATTRIBUTE_UNUSED`.
This is because such variables may have possible uses in the future.

Others are just removed.

`ATTRIBUTE_UNUSED` (`__attribute__((unused))`) marks a variable *possibly unused* and suppresses warnings about "written but not read thereafter" or just "unused" variables.

Note that it only means a variable is "possibly unused".  Even if a variable with this attribute is "used", it's completely safe (removing the attribute when a variable is started to be used is definitely better, though).
