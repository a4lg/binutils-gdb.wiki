# Cleaning: Remove unused substitution (`sim`, `@CXXFLAGS@`)

*   Status: Merged for GDB 13.1
*   Branch: [`sim-config-remove-unused-subst`](https://github.com/a4lg/binutils-gdb/tree/old/sim-config-remove-unused-subst)
*   Tracking PR: [#76 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/76)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/gdb-patches/2022-October/192826.html) (2022-10-19)

# Feature Description

Not only that `sim/configure.ac` does not `AC_SUBST` `CXXFLAGS`, unless we need C++ compiler like `CXX`, substitution `@CXXFLAGS@` is useless.

Because of this, this patch removes this substitution.
