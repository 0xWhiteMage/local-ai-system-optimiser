# Wave: entry 2366 (2026-12-25)

## 2366. strix halo infinity cache keeps workloads clear of the 256 gb/s dram limit: cache-absorbed demand would otherwise exceed bandwidth — measurement — https://old.chipsandcheese.com/2025/10/21/evaluating-the-infinity-cache-in-amd-strix-halo/
- Grade: A- (hardware measurement)
- Bucket: amd-inference. The memory-side cache's role quantified: several workloads would be dram-bound without it — bandwidth demand exceeds 335 gb/s uncached. Cache hit rate determines effective bandwidth — workload-dependent again. Decode's streaming pattern hits cache poorly, which is why decode bandwidth tracks dram not cache. Explains the decode-prefill bandwidth utilization asymmetry.
