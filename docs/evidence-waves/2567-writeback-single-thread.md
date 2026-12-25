# Wave: entry 2567 (2026-12-25)

## 2567. kernel writeback single threaded per device: splitting io across multiple disks multiplies writeback throughput because each device gets its own flusher thread — 23 percent throughput 59 percent latency improvement — ebpf analysis — https://arxiv.org/abs/2609.12597
- Grade: A- (peer-reviewed ebpf measurement)
- Bucket: storage-io. The writeback parallelism mechanism quantified: kernel io stalls invisible to standard profiling cost a quarter of throughput because one device means one writeback thread regardless of bandwidth provisioned. Storage topology decisions interact with kernel threading structure — capacity planning must count devices not just iops. Direct io bypasses the entire mechanism.
