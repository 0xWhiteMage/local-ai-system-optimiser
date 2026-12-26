# Wave: entry 3287 (2026-12-26)

## 3287. transparent hugepages are overly aggressive in committing memory and too coarse-grained for memory offloading: promotions lack responsiveness and concurrency — measurement — https://doi.org/10.1145/3830422.3830432

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The thp granularity mismatch documented at the os research frontier: 2mb pages commit memory in units too large for fine-grained tiering — the page size itself defeats partial-residency strategies. Offloaded workloads need promotion responsiveness thp cannot provide. Another structural limitation beyond fragmentation: hugepages are all-or-nothing in a world that needs fractions.
