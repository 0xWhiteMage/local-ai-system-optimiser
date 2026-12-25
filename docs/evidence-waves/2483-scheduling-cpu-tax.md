# Wave: entry 2483 (2026-12-25)

## 2483. cpu scheduling overhead significant in serving engines: scheduling time measurable fraction of iteration time in vllm and sglang — profiling study — https://mlsys.wuklab.io/posts/scheduling_overhead/
- Grade: B+ (profiling study)
- Bucket: serving-config. The python-scheduler tax in serving engines quantified: cpu-side scheduling is a measurable per-iteration cost — the gpu waits on python. Connects to the gc-cost and cpu-dispatch-bound evidence: serving throughput is partly a cpu story even when compute is gpu. Engine internals determine how much cpu headroom serving needs.
