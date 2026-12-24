# Wave: entry 1089 (2026-12-24)

## 1089. phoronix THP madvise-vs-always on linux 6.18: llama.cpp slightly faster under madvise — phoronix — https://www.phoronix.com/review/thp-madvise-always/4
- Grade: B+ (multi-workload controlled benchmarking)
- Bucket: thp-inference. Cross-workload comparison on Linux 6.18 LTS: CPU inferencing with llama.cpp was slightly faster with madvise than always; ClickHouse/Pogocache showed no difference; nginx slightly favored madvise — independent cross-validation that system-wide always does not help inference.
