# Wave: entry 5724 (2026-12-26)

## 5724. zswap writeback breaks workingset refault detection in two independent ways corrupting the reclaim feedback loop that protects hot memory making compressed swap subtly harmful to reclaim intelligence even when functioning correctly — kernel patch documented — https://lists.openwall.net/linux-kernel/2026/09/11/978

- Grade: A- (kernel patch documentation)
- Bucket: zswap-evidence. The zswap feedback corruption: writeback destroys refault tracking making reclaim decisions worse with compressed swap than without — kernel documented.
