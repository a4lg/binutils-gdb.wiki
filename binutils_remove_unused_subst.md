# Cleaning: Remove unused substitution (`binutils`, `@PROGRAM@`)

*   Status: Merged for Binutils 2.40
*   Branch: [`binutils-remove-unused-subst`](https://github.com/a4lg/binutils-gdb/tree/old/binutils-remove-unused-subst)
*   Tracking PR: [#75 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/75)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-October/123706.html) (2022-10-19)

# Feature Description

Unlike other substitution, this substitution of `@PROGRAM@` was done in `binutils/Makefile` and it was intended for `binutils/cxxfilt.man`.
`@PROGRAM@` in `binutils/cxxfilt.man` is removed in [the commit 0285c67df190](https://sourceware.org/git/?p=binutils-gdb.git;a=commit;h=0285c67df190b85c05973783e204cd1869644c76) ("Automate generate on man pages") in 2001 and `@PROGRAM@` is ineffective since then.

Because `PROGRAM` substitution does nothing, removing this manual substitution should be completely safe.
