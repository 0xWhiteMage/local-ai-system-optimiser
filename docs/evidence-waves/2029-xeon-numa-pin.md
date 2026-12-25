# Wave: entry 2029 (2026-12-25)

## 2029. dual-xeon cpu inference: single-numa pinning worth plus 21 percent decode, cross-numa full-width threading collapses decode below 1 tok/s — measured with variance reporting — https://huggingface.co/HelloSun/Spark-x2.6-4b-gguf-llama.cpp-cpu
- Grade: B+ (controlled measurement with error bars)
- Bucket: numa. Yet another replication of the numa-placement evidence on a third platform class: pinning to one node is worth 21 percent, pinning wrong is catastrophic (sub-1 tok/s). Notably reports the decode path is latency-and-sync-bound at 100gb/s effective of 300 measured — not bandwidth-bound — because of per-token graph-op barriers. Explains why bandwidth math alone mispredicts cpu decode: synchronization overhead is the tax, and numa placement multiplies it.
