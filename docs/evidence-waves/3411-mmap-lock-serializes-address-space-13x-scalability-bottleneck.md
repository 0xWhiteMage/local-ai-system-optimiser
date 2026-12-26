# Wave: entry 3411 (2026-12-26)

## 3411. linux mmap_lock serializes multithreaded address space operations making concurrent mmaps and pagefaults contend: fixing it yields 13.1x mmap throughput and 3.19x apache — measurement — https://dl.acm.org/doi/abs/10.1145/3731569.3764807

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The address-space scalability wall documented: even read access to the lock contends across cores — multithreaded applications sharing one address space serialize inside the kernel. Explains part of inference server scaling ceilings: memory operations themselves bottleneck before any tuning matters. Kernel structural not configurable.
