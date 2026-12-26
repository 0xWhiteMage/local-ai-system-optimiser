# Wave: entry 5533 (2026-12-26)

## 5533. zswap with inadequate shrink worker made kernel builds 21 percent slower because broken reclaim compromised lru ordering demonstrating that compressed memory can be worse than disk swap when shrink logic fails — kernel maintainer measurement — https://lwn.net/Articles/933095/

- Grade: A (kernel maintainer measurement, LWN)
- Bucket: zswap-evidence. The zswap inversion exact: compressed swap can be slower than disk swap when shrink ordering breaks making zswap correctness dependent on reclaim logic — kernel measured. read only posture validated again.
