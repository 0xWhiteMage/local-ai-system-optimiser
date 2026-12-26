# Wave: entry 3627 (2026-12-26)

## 3627. memory compaction success rates vary dramatically by workload with xsbench runs showing most compaction failing: compaction effectiveness is workload-allocation-pattern-dependent not a universal remedy — measurement — https://usenix.org/system/files/atc20-zhu-weixi_0.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The compaction-efficacy variance documented: the same machinery succeeds or fails depending on how the workload distributed its allocations — placement history determines recoverability. Explains why compaction-based solutions show inconsistent results across benchmarks. Compaction cannot be evaluated independently of the fragmentation it faces.
