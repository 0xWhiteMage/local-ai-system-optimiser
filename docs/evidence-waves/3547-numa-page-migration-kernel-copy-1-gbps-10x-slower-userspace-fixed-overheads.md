# Wave: entry 3547 (2026-12-26)

## 3547. kernel numa page migration copies at only 1 gb-s — far slower than userspace copies — with fixed overheads of 160-400 microseconds per call plus per-page management costs: migration is expensive by construction — measurement — https://www.kernel.org/doc/ols/2009/ols2009-pages-101-110.pdf

- Grade: A- (kernel developer measurement)
- Bucket: numa. The migration cost structure quantified at mechanism level: locking page-table manipulation and unoptimized copies make kernel migration 10x slower than the memory it moves — autonuma migration storms consume bandwidth at terrible efficiency. Explains the autonuma energy cost finding. Rebalancing must be rare to be profitable.
