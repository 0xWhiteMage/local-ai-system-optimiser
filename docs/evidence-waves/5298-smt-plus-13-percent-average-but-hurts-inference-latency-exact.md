# Wave: entry 5298 (2026-12-26)

## 5298. smt improves average server throughput 13 percent across 120 epyc benchmarks but hurts openvino inference latency and memory bandwidth limited workloads making smt workload dependent — controlled measurement — https://www.phoronix.com/review/amd-epyc-zen5-smt/6

- Grade: B+ (controlled measurement, 120+ benchmarks)
- Bucket: linux-cpu. The smt tradeoff replicated: throughput workloads benefit while inference latency suffers making blanket disable wrong and workload aware detection correct — validated replicated.
