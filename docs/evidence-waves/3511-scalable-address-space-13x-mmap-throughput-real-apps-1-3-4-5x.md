# Wave: entry 3511 (2026-12-26)

## 3511. linux mmap_lock serializes address-space operations so severely that a scalable design improves mmap throughput 13.1x and real applications 1.27-4.49x: the kernel address-space lock bottlenecks multithreaded memory use — measurement — https://dl.acm.org/doi/abs/10.1145/3731569.3764807

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The mmap_lock cost quantified on production-class workloads: leveldb gains 4.49x and apache 3.19x purely from parallelizing the address space — memory management infrastructure itself is the scaling ceiling before any tuning. Inference servers doing concurrent mapping and faulting hit this lock. Kernel-internal serialization is invisible to application profiling.
