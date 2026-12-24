# Wave: entry 1132 (2026-12-24)

## 1132. linux io schedulers introduce up to 63.4 percent overhead on nvme; kyber/bfq cut p99 99.3 percent under interference — SPEC ICPE paper — https://research.spec.org/icpe_proceedings/2024/proceedings/p154.pdf
- Grade: A (peer-reviewed systematic characterization, 23 observations, open datasets)
- Bucket: io-schedulers. On million-IOPS NVMe: CPU is the primary storage-stack bottleneck, I/O schedulers can add 63.4% performance overhead, but Kyber/BFQ deliver 99.3% lower P99 latency than none/mq-deadline under interfering workloads — scheduler choice matters only under multi-tenant interference; single-purpose inference machines correctly default to none.
