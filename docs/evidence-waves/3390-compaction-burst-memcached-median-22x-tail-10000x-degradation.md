# Wave: entry 3390 (2026-12-26)

## 3390. memory compaction bursts degrade memcached median latency 22x and p99.999 latency 10000x: compaction events define service tail latency — measurement — https://doi.org/10.1145/3373376.3378451

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The compaction tail-cost mechanism quantified at the extreme: short bursts produce multi-second latency spikes invisible in averages. Explains why oracle redis couchbase and mongodb all vendor-recommend disabling thp — the cost is tail-shaped not mean-shaped. Validates compaction-stall detection shipped in the doctor.
