# Wave: entry 4105 (2026-12-26)

## 4105. major page faults cost a median 262 thousand cycles with tail-heavy distribution averaging one million: storage-backed faults are orders of magnitude costlier than minor faults with extreme tails — measurement — https://arxiv.org/abs/1811.01412

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The fault cost hierarchy quantified: major faults cost hundreds of thousands of cycles with multi-millisecond tails making any storage-backed memory access a catastrophic latency event — page fault cost is bimodal by orders of magnitude. Memory pressure creates latency cliffs. Fault type determines fault cost.
