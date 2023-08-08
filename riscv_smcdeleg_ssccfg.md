# Draft Extension: `Smcdeleg` and `Ssccfg`

*   Branch: [`riscv-smcdeleg-ssccfg`](https://github.com/a4lg/binutils-gdb/tree/riscv-smcdeleg-ssccfg)
*   Tracking PR: [#126 (view Pull Request and Diff)](https://github.com/a4lg/binutils-gdb/pull/126)
*   Mailing List:
    *   Not yet

# Requires

*   [Extension: `Zicntr` and `Zihpm`](./riscv_zicntr_zihpm) (Hardware Performance Counters)
*   [Draft Extension: `Smcsrind` and `Sscsrind`](./riscv_smcsrind_sscsrind) (Indirect CSR access)

# Feature Description

This commit adds support for two extensions from the Supervisor Counter Delegation Architecture Extension specification (`Smcdeleg` and `Ssccfg`) based on the latest documentation (as of 2023-08-07):
<https://docs.google.com/document/d/1s-GeH5XpHBLzbQZucA8DPA7vvF7Xvf_nrPbrU2YLBcE>
