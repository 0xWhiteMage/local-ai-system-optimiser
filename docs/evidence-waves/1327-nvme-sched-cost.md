# Wave: entry 1327 (2026-12-24)

## 1327. io schedulers cost up to 63.4 percent throughput on fast nvme; cpu is the storage-stack bottleneck at millions of iops — systematic characterization — https://research.spec.org/icpe_proceedings/2024/proceedings/p154.pdf
- Grade: A (peer-reviewed systematic characterization, 23 observations)
- Bucket: io-scheduling. Linux storage scheduling on modern NVMe measured: schedulers introduce up to 63.4% performance overhead and CPU is the primary storage-stack bottleneck at million-IOPS rates — yet Kyber/BFQ deliver 99.3% lower P99 under multi-tenant interference. The scheduler tradeoff is throughput-vs-tail-isolation: single-tenant inference machines want none, contended machines may want kyber. Hardware-speed-dependent, never universal.
