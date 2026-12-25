# Wave: entry 1834 (2026-12-25)

## 1834. linux io schedulers can cost 63.4 percent performance on modern nvme; cpu is the primary storage-stack bottleneck at million-iops scale — but kyber/bfq cut p99 latency 99.3 percent under interference — nvme scheduler characterization — https://research.spec.org/icpe_proceedings/2024/proceedings/p154.pdf
- Grade: A (systematic peer-reviewed characterization)
- Bucket: io-storage. The scheduler trade space quantified on fast storage: schedulers cost throughput on uncontended workloads but buy two orders of magnitude of tail latency under interference. The right scheduler depends on whether the storage is shared — for a dedicated inference box doing sequential model loads, none/mq-deadline wins; for a shared system, kyber. No universal answer, again — and the cpu-cost-per-iop dimension means storage performance is partly a cpu budget problem.
