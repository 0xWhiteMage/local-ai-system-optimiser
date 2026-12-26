# Wave: entry 3190 (2026-12-26)

## 3190. kernel writeback is drained by a single flusher thread per device: on high-latency cloud block storage this hidden bottleneck dominates oltp stalls — measurement — https://arxiv.org/abs/2609.12597

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-io. The writeback serialization mechanism documented: buffered io delegates flushing to one kernel thread per device — storage latency directly serializes into application stalls regardless of device bandwidth. Explains io stall patterns on network storage: the bottleneck is the flush pipeline depth, not the storage. Kernel io architecture assumptions lag storage technology.
