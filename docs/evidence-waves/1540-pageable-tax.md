# Wave: entry 1540 (2026-12-24)

## 1540. pageable host-to-device transfers are bottlenecked by an invisible cpu-side copy: pinned staging copies at single-thread memory speed before dma starts — cuda transfer analysis — https://research.spec.org/icpe_proceedings/2019/proceedings/p209.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: memory-transfer. The pageable-transfer hidden tax: cudaMemcpy from normal allocations first copies through a driver-managed pinned buffer at single-CPU-thread memory speed — the interconnect bandwidth is never the limit. Pinned-to-GPU achieves near-theoretical 80GB/s while pageable caps at copy speed. Model-load and KV-transfer paths through unpinned memory pay a serialization tax invisible in bandwidth specifications.
