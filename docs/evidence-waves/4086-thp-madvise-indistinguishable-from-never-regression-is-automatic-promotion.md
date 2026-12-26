# Wave: entry 4086 (2026-12-26)

## 4086. thp madvise is statistically indistinguishable from never on redis while always degrades throughput 14.5 percent: the regression is caused by automatic promotion not hugepage overhead per se — measurement — https://www.ijcaonline.org/archives/volume187/number131/chavali-ijca-2026-0d863fc2cc22.pdf

- Grade: A (peer-reviewed controlled measurement)
- Bucket: linux-memory. The thp failure attribution isolated: madvise performing identically to never proves the harm comes from the automatic promotion machinery not from huge pages themselves meaning thp policy selection is really promotion-policy selection — the mechanism is the promotion not the page. Always-mode is the problem. Hugepages themselves are neutral.
