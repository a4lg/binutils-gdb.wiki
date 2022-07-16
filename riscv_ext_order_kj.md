# Extension Handling: Fix canonical extension order (`K` and `J`)

*   Status: Merged for 2.39
*   Branch: [`riscv-ext-order-kj`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-ext-order-kj)
*   Tracking PR: none
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-March/120277.html) (2022-03-28)

# Issue Fixed

This patchset fixes canonical extension ordering `K` and `J`.

*   Before: `J` → `K`
*   After: `K` → `J`

This is synchronized [with a GCC patch](https://gcc.gnu.org/pipermail/gcc-patches/2022-May/595372.html).
