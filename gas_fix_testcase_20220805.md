# GAS: Fix a broken testcase (2022-08-05)

*   Status: Merged for 2.40
*   Branch: [`gas-fix-testcase-20220805`](https://github.com/a4lg/binutils-gdb/tree/old/gas-fix-testcase-20220805)
*   Tracking PR: [#33 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/33)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-August/122211.html) (2022-08-05)
    *   [PATCH v2](https://sourceware.org/pipermail/binutils/2022-August/122214.html) (2022-08-05)
    *   [PATCH v3](https://sourceware.org/pipermail/binutils/2022-August/122216.html) (2022-08-05)

# Issues Fixed

The commit [1369522f36eece1b37139a81f7f2139ba3915172](https://sourceware.org/git/?p=binutils-gdb.git;a=commit;h=1369522f36eece1b37139a81f7f2139ba3915172) ("Recognize the new ELF compression type for ZSTD.") added the new ELF compression type but it accidentally broke a GAS testcase.

Since `2` is now a valid compression type `ELFCOMPRESS_ZSTD`, the `.word 2` line in section10.s which expects an **unknown** compression type needs to be changed in some way.

This commit fixes by testing `SHF_LINK_ORDER` (`128`) instead.
