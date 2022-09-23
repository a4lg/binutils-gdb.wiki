# psABI: Assign DWARF register numbers to vector registers

*   Branch: [`riscv-psabi-dwarf-vector-regs`](https://github.com/a4lg/binutils-gdb/tree/riscv-psabi-dwarf-vector-regs)
*   Tracking PR: [#37 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/37)
*   Mailing List:
    *   [PATCH v1](https://sourceware.org/pipermail/binutils/2022-August/122390.html) (2022-08-12)
    *   [PATCH v2](https://sourceware.org/pipermail/binutils/2022-August/122394.html) (2022-08-12)
    *   [PATCH v3](https://sourceware.org/pipermail/binutils/2022-September/123007.html) (2022-09-22)

# Feature Description

According to the [RISC-V ABIs Specification, version 1.0-rc4](https://github.com/riscv-non-isa/riscv-elf-psabi-doc/releases/tag/v1.0-rc4), all vector registers are assigned DWARF register numbers.
RISC-V ABIs Specification (riscv-elf-psabi-doc) is not ratified yet but at least frozen.  So, I consider it's stable to upstream it.  According to the documentation, it has register numbers 96 (`v0`) – 127 (`v31`).

I also added DWARF register number tests not just for CSRs (existing) and vector registers (I just added), but also for GPRs (0–31) and FPRs (32–63).
