# `sim`: Use `getopt_long` instead of `getopt`

*   Status: Merged for GDB 13.1
*   Branch: [`sim-use-getopt-long`](https://github.com/a4lg/binutils-gdb/tree/old/sim-use-getopt-long)
*   Tracking PR: [#74 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/74)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/gdb-patches/2022-October/192803.html) (2022-10-18)
    *   [PATCH v2](https://sourceware.org/pipermail/gdb-patches/2022-October/193115.html) (2022-10-25)
    *   [PATCH v3](https://sourceware.org/pipermail/gdb-patches/2022-October/193168.html) (2022-10-26)
    *   [PATCH v4](https://sourceware.org/pipermail/gdb-patches/2022-October/193200.html) (2022-10-27)

# Related

*   [Fix: Declare `getopt` function on older GNU libc](./include_getopt_fix_on_old_glibc)

# Issue Solved

Because of Libiberty hack, `getopt` on GNU libc (2.25 or before) is currently unusable on sim, causing a regression on CentOS 7.

Getting rid of `include/getopt.h` is the best solution to avoid hacking but as a short-term solution, this commit replaces calls to `getopt` to call `getopt_long`.
