# Fix: Declare `getopt` function on older GNU libc

*   Status: Rejected / Withdrawn (because it is too "hacky")
*   Branch: [`include-getopt-fix-on-old-glibc`](https://github.com/a4lg/binutils-gdb/tree/old/include-getopt-fix-on-old-glibc)
*   Tracking PR: [#73 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/73)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-October/123544.html) (2022-10-13)

# Issue Solved

My [commit `340aa4f6872c`](https://sourceware.org/git/?p=binutils-gdb.git;a=commit;h=340aa4f6872ca3c4f7fc4a79671537064d0ca91f) (part of [Clang: Suppress warnings if built with Clang (`sim`)](./clang_nowarn_sim_common)) is [reported to break CentOS (7) build](https://sourceware.org/pipermail/gdb-patches/2022-October/192616.html).
It took a while to figure out but [I finally found a cause](https://sourceware.org/pipermail/gdb-patches/2022-October/192645.html).

This issue is reproduced by `make all-sim` with (for example):

*   `--target=m32c-unknown-elf`
*   `--target=rl78-unknown-elf`

The reason I initially could not reproduce issue is because this bug only occurs on GNU libc 2.25 or before.

On GNU libc 2.25 or before, `<unistd.h>` includes `<getopt.h>` with `__need_getopt` macro defined (to declare `getopt` function).
That `<getopt.h>` is intended to be a part of GNU libc but `<unistd.h>` actually includes `include/getopt.h` in this project.

If `HAVE_DECL_GETOPT` is defined to `1` and `include/getopt.h` is included from GNU libc's `<unistd.h>`, declaration of `getopt` is suppressed, causing errors on `getopt` callers.
This issue is possibly hidden so long because there are not so many true `getopt` callers in Binutils, GDB and GCC. Still, this issue needs to be fixed for following components:

*   Binutils: `gprofng`  
    (not currently affected due to the configuration script but will be)
*   GDB (`sim`): M32C simulator
*   GDB (`sim`): RL78 simulator

To avoid not defining proper `getopt` declaration, we have to check `__need_getopt` macro to detect this include path.
With this commit, even if `HAVE_DECL_GETOPT` is `1`, `getopt` is declared if:

*   The standard C library is GNU libc and
*   `__need_getopt` macro is defined (`<unistd.h>` includes `<getopt.h>` to declare `getopt` function).
