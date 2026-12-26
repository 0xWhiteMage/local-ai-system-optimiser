# Wave: entry 2739 (2026-12-26)

## 2739. swappiness 150 versus 60 on a zram host measured with psi: stalls 3.4-5.4ms versus 8.7-35.8ms, cache preserved 545-660mb versus dropped to 73mb, memory actually returned — controlled measurement — https://josetilabs.com/en/blog/zram-em-um-host-de-5-8-gb.html

- Grade: B (controlled measurement)
- Bucket: linux-memory. The zram-swappiness inversion measured directly with stall accounting: the low-swappiness universal advice costs 8x the stall time on a zram host because the kernel drops warm cache instead of compressing cold anonymous pages — and never returns the memory. Replication with mechanism of the swappiness-greater-than-100 correctness finding: the kernel's file-versus-anon balance is the decision that matters, and zram inverts which side is cheap. Read-only posture validated again: the correct value is host-specific, but the wrong direction is measurably wrong.
