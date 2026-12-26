# Wave: entry 4728 (2026-12-26)

## 4728. fio with direct io saturates nvme at 900k random reads per second while mmap performs significantly worse even with matching access-pattern hints because fault serialization cannot feed the device — measurement — https://www.vldb.org/cidrdb/papers/2022/p13-crotty.pdf

- Grade: A- (peer-reviewed measurement, CIDR)
- Bucket: linux-memory. The mmap io-bound failure final: page-fault-driven reading cannot generate enough io parallelism for modern nvme making mmap fundamentally unsuited to larger-than-memory workloads — fault-serialized. parallelism-starved. explicit io wins.
