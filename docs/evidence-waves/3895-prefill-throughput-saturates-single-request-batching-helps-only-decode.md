# Wave: entry 3895 (2026-12-26)

## 3895. prefill throughput nearly saturates with a single request while decode throughput grows linearly with batch: batching is a decode-phase optimization exclusively — measurement — https://www.usenix.org/system/files/osdi24-agrawal.pdf

- Grade: A (osdi measurement)
- Bucket: serving. The batching asymmetry formalized at osdi: batching boosts decode immensely but has little effect on prefill because prefill already saturates compute — mixed batches therefore export decode capacity loss to prefill interference. Phase separation rationale mechanized. Batching strategy is phase-specific engineering.
