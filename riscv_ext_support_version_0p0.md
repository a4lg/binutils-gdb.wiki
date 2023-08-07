# Fix: Support Extension version 0.0

*   Status: WITHDRAWN  
    (as 0.0 is intentionally handled as invalid)
*   Branch: [`riscv-ext-support-version-0p0`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-ext-support-version-0p0)
*   Tracking PR: [#122 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/122)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2023-August/128834.html) (2023-08-07)

# Issue Solved

Before this commit, ISA string (component) `"xextname0p0"` is handled as the extension `Xextname` without any version information.

However, this is not what `"xextname0p0"` meant (`Xextname` version 0.0) and the parser needs to be fixed.

This change makes able to handle version 0.0 and enable handling placeholder extensions (with *actual* version number) easily (without being handled as an unknown version).
