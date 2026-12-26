# Wave: entry 2852 (2026-12-26)

## 2852. one decode step on dgx spark contains 1813 gpu kernels inside a single cuda graph replay: kernel count misleading since not separate submissions — nsight systems profiling — https://sagarpandita.com/experimental/dgx-spark-inference-profiling.html

- Grade: B+ (instrumented profiling)
- Bucket: decode-physics. The kernel-launch anatomy measured: even with cuda graphs, a decode step is nearly two thousand kernel executions — the per-token work is massively parallel in launch terms while serial in dependency terms. Explains both why launch overhead dominated pre-graphs and why decode remains latency-bound: the critical path through 1813 kernels is memory-latency chained, not launch-limited.
