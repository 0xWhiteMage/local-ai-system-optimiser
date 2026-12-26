# Wave: entry 3090 (2026-12-26)

## 3090. no single mutex lock algorithm is best for more than 52 percent of workloads, every lock harms several applications, and the best lock changes with thread count: even locking has no universal answer — 27-algorithm 35-application study — https://files.usenix.org/s3fs-public/cdn/atc16_paper-guiroux.pdf

- Grade: A (peer-reviewed comprehensive study)
- Bucket: linux-scheduling. The no-universal-answer pattern replicated at the most primitive systems layer: synchronization primitives — the simplest, most-studied performance mechanism in computing — are workload-and-scale dependent with no dominant choice. If locks cannot have a universal optimum, the inference stack above them certainly cannot. The strongest possible meta-evidence for the tier structure.
