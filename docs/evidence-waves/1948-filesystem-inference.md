# Wave: entry 1948 (2026-12-25)

## 1948. filesystem choice affects inference startup only under cold cache: btrfs fastest cold in one setup, gaps vanish warm — ext4 lowest power up to 65 percent — latency difference driven by model-loading stage — controlled comparison — https://journal.kci.go.kr/kiots/archive/articleView?artiId=ART003353362
- Grade: B+ (controlled repeated measurement)
- Bucket: io-storage. Filesystem as an inference variable: measurable cold-start differences but workload-dependent winners (xfs sequential throughput, ext4 latency stability and power, btrfs cold-load in one study). Warm cache erases the difference — yet another variable that matters only in specific operating regimes. No universal filesystem recommendation for inference; the workload determines whether it matters at all.
