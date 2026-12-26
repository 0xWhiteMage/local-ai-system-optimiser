# Wave: entry 3085 (2026-12-26)

## 3085. cloud storage writeback drains through a single kernel flusher thread per device: stalls invisible to iostat cost 70 percent of throttle pauses, fixed by adding drains not bandwidth — kernel tracing measurement — https://arxiv.org/abs/2609.12597

- Grade: A (peer-reviewed kernel measurement)
- Bucket: storage-io. The writeback path structure documented: parallel bandwidth means nothing when the drain is serial — buffered io inherits a hidden single-threaded bottleneck per device. Invisible to every standard counter because the stall is a pause, not io activity. Explains dirty-ratio tuning inconsistency across deployments: the bottleneck is structural, and sysctl tuning cannot add flusher threads.
