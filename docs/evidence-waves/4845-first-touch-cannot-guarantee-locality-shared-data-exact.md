# Wave: entry 4845 (2026-12-26)

## 4845. first-touch allocation cannot guarantee local accesses because threads on multiple nodes share data making the default policy structurally unable to deliver its design goal — analysis — https://dl.acm.org/doi/pdf/10.1145/2814328

- Grade: A- (peer-reviewed analysis)
- Bucket: linux-memory. The first-touch structural limitation: the default policy optimizes for a single-threaded world making it wrong by design for shared-memory multithreaded inference — structurally limited. shared-data blind. default wrong.
