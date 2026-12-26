# Wave: entry 2930 (2026-12-26)

## 2930. linux split-lru design history: systems with large anonymous memory scan it over and over to reach page cache, causing catastrophic cpu use and lock contention above 128gb ram — kernel design documentation — https://linux-mm.org/PageReplacementDesign

- Grade: A (kernel design documentation)
- Bucket: linux-memory. The original scaling motivation documented: lru scanning cost is proportional to memory that should not be evicted, not memory that should — large-memory inference hosts pay scanning cpu proportional to their model weights every time page cache pressure arises. Explains observed reclaim-storm behavior on large-memory hosts and validates the watermark-headroom posture: avoiding reclaim avoids the scan entirely.
