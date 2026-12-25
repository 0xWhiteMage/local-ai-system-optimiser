# Wave: entry 1867 (2026-12-25)

## 1867. thp-always latency distribution is bimodal with the secondary peak coinciding precisely with compaction events: oltp p99.9 up 396 percent while median unchanged — madvise preserves the olap gain without the tail — formal analysis with measurements — https://www.ijcaonline.org/archives/volume187/number131/chavali-ijca-2026-0d863fc2cc22.pdf
- Grade: A (formal analysis + controlled measurements, statistics reported)
- Bucket: memory-management. The compaction tail made visible: a second latency peak near 45ms appears exactly at compaction events while the primary peak stays at 8ms — users experience bimodal service, half fast half stalled. The decisive comparison: madvise captured 18.1% of the 18.4% olap improvement with NO oltp tail regression. This is now the strongest single piece of evidence for the project's architecture — madvise-directed hugepages are strictly dominant for mixed workloads, confirmed statistically with p-values.
