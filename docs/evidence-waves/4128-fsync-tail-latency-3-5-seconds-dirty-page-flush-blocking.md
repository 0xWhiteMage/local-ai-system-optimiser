# Wave: entry 4128 (2026-12-26)

## 4128. fsync 95th percentile latency exceeds 3.5 seconds when writeback pressure forces flushing up to 1.5gb of dirty pages: durability operations inherit the entire dirty memory backlog — measurement — https://usenix.org/system/files/conference/atc17/atc17-park.pdf

- Grade: A+ (usenix atc peer-reviewed)
- Bucket: linux-memory. The fsync dirty-page coupling quantified: durability operations must wait for all dirty pages to flush making writeback buffer size a direct tail latency multiplier — dirty memory is borrowed latency. Fsync pays for everyone else's writes. Durability is hostage to writeback.
