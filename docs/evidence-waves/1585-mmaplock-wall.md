# Wave: entry 1585 (2026-12-24)

## 1585. mmap_lock serialization measured at 1.7-3.4x on 80 cores: shared address space operations are the multicore scalability wall — rcu balanced trees — https://doi.org/10.1145/2189750.2150998
- Grade: A (peer-reviewed)
- Bucket: kernel-scaling. The single per-process address-space lock caps multithreaded scalability: soft page faults serialize against every mapping mutation. RCU-based designs recover 1.7-3.4x at 80 cores. Inference servers with many threads faulting model pages hit exactly this wall — which is why pre-faulting weights at load time (mlock/populate) rather than faulting them in lazily during serving matters.
