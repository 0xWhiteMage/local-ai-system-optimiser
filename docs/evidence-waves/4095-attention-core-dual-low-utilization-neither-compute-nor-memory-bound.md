# Wave: entry 4095 (2026-12-26)

## 4095. attention kernels show dual-low utilization with sm below 50 percent and dram dropping below 2 percent in small-batch decode: attention drives neither resource effectively making it latency-bound not throughput-bound — measurement — https://dl.acm.org/doi/full/10.1145/3832810.3832894

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The attention utilization paradox documented: attention is neither compute nor bandwidth limited in the usual sense because kernel launch and dependency latency dominate making it a latency-bound operator — attention optimization is a latency problem not a throughput problem. Attention is dependency-bound. Utilization metrics mislead for attention.
