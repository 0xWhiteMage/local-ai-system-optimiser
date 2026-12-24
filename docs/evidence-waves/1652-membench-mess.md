# Wave: entry 1652 (2026-12-24)

## 1652. memory benchmarking itself is a mess: bandwidth-latency curves differ by read-write traffic composition because write-allocate turns every store into a read plus write — mess characterization — https://arxiv.org/pdf/2405.10170
- Grade: A- (systematic measurement)
- Bucket: measurement. Memory-system numbers without traffic composition are meaningless: write-allocate cache policy means stores cost read+write bandwidth, so the bandwidth-latency curve is a family indexed by read-write ratio. Single-point memory benchmarks mischaracterize the system. Inference decode is nearly pure-read while weight loading is write-heavy — they operate on different curves of the same machine.
