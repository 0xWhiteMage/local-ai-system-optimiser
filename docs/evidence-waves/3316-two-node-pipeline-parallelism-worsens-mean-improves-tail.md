# Wave: entry 3316 (2026-12-26)

## 3316. two-node gb10 pipeline parallelism raises throughput 13.9 percent and improves p99 13.9 percent but degrades mean latency 6.7 percent: pipeline coordination taxes every request — measurement — https://doi.org/10.83983/icct2026.1730

- Grade: B (peer-reviewed measurement)
- Bucket: parallelism. The mean-tail inversion documented: pipeline parallelism buys capacity and tail at the cost of arithmetic mean — per-request coordination cost is real even when aggregate wins. Parallel efficiency only 57 percent at two nodes: the second node is worth half a node. Scaling decisions depend on which latency percentile matters.
