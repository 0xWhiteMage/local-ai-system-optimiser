# Wave: entry 4655 (2026-12-26)

## 4655. memory allocation latency dominates overall query latency under memory pressure with userspace adaptive reservation reducing p99 tail query latency by up to 40 percent and slo violations by 84 percent — measurement — https://arxiv.org/abs/2109.02922

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The allocation-latency pathway: under pressure the allocator path itself becomes the latency dominant term making memory headroom a latency-critical requirement not a throughput one — allocation dominates. headroom is latency. slo violation down 84 percent.
