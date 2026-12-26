# Wave: entry 3042 (2026-12-26)

## 3042. kernel samepage merging incurs datacenter tax degrading co-running applications: page comparison and checksum consume most scanning cpu — hyperscalers deploy it only selectively — production analysis — https://www.usenix.org/system/files/atc25-ji.pdf

- Grade: A- (peer-reviewed production analysis)
- Bucket: linux-memory. The deduplication cost structure measured: memory savings from ksm are bought with continuous cpu scanning that interferes with everything else on the host — memory efficiency and cpu efficiency trade directly. Another replication that no free lunch exists in memory management: the os-level memory saving mechanisms all carry performance costs in different currencies.
