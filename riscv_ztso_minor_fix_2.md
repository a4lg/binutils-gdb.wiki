# Fix: `riscv_set_tso` declaration

*   Status: Obvious; Merged for Binutils 2.40
*   Branch: [`riscv-ztso-minor-fix-2`](https://github.com/a4lg/binutils-gdb/tree/old/riscv-ztso-minor-fix-2)
*   Tracking PR: None
*   Mailing List:
    *   [COMMITTED PATCH](https://sourceware.org/pipermail/binutils/2022-September/122998.html) (2022-09-21)

# Issue Solved

Obvious change related to `-Werror=strict-prototypes` is committed.

Change:
*   Before:  
    `static void riscv_set_tso () { ... }`
*   After:  
    `static void riscv_set_tso (void) { ... }`

The former `()` is used on function prototypes of old C standards, possibly meaning a function with indeterminate arguments (deprecated though).
To avoid ambiguity, we need to use `(void)` for function declaration with no arguments.
