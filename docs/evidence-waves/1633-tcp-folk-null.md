# Wave: entry 1633 (2026-12-24)

## 1633. tcp buffer tuning in datacenters mostly does nothing: no performance enhancement observed because linux autotuning already adapts buffers — manual sysctl intervention is solving a solved problem — exploration measurement — https://arxiv.org/html/1905.01194v3
- Grade: B+ (systematic measurement)
- Bucket: networking. Folk TCP tuning measured: in datacenter conditions the commonly recommended sysctl changes produce no observable improvement because kernel autotuning already sizes buffers adaptively since Linux 2.6. Manual buffer tuning only matters at long-RTT WAN scale (100Mbps→8Gbps at 366ms RTT) — irrelevant for datacenter inference fabric. Another piece of copy-paste tuning wisdom that fails replication.
