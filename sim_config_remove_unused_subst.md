# Cleaning: Remove unused substitution (`sim`, `@CXXFLAGS@`)

*   Branch: [`sim-config-remove-unused-subst`](https://github.com/a4lg/binutils-gdb/tree/sim-config-remove-unused-subst)
*   Tracking PR: [#76 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/76)
*   Mailing List:
    *   Not yet

# Feature Description

Not only that `sim/configure.ac` does not `AC_SUBST` `CXXFLAGS`, unless we need C++ compiler like `CXX`, substitution `@CXXFLAGS@` is useless.

Because of this, this patch removes this substitution.
