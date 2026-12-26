# Wave: entry 2991 (2026-12-26)

## 2991. transforming random io into sequential improves mysql throughput 63 percent on hdd but costs 3.5 percent on nvme: optimization value inverts with device class because random-sequential gap collapsed — vldb measurement — https://www.vldb.org/pvldb/vol16/p1712-he.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: storage. The device-dependent inversion documented: optimizations encoding hdd-era physics become costs on nvme — sequentiality itself is no longer the objective when random access is fast. Storage tuning wisdom expires with device generations: configuration advice must name its device class. Another replication of no-universal-configuration at the storage layer.
