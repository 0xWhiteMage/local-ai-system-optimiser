# Wave: entry 1329 (2026-12-24)

## 1329. thp always regression formally quantified: redis -14.5 percent throughput +492 p99 +613 p99.9 while madvise is indistinguishable from never — formal analysis — https://www.ijcaonline.org/archives/volume187/number131/chavali-ijca-2026-0d863fc2cc22.pdf
- Grade: A (controlled statistical analysis, three trials, Wilcoxon-validated)
- Bucket: thp. The strongest THP-tiering evidence yet: `always` costs Redis 14.5% throughput, +492% P99, +613% P99.9 and +49.7% RSS while `madvise` is statistically indistinguishable from `never` (p=0.62) — the regression is caused by automatic promotion, not huge pages themselves. OLTP latency goes bimodal with a 45ms compaction-event peak. Correctly tiered madvise captures the win (25-40% random-access improvement elsewhere) without the tail.
