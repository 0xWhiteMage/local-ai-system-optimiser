# Wave: entry 4590 (2026-12-26)

## 4590. memory pressure triggers macos page compression of active kv cache pages forcing every decode step to pay decompression before attention and recompression after growing wall time 2.5x silently with no error signal — measurement — https://arxiv.org/abs/2609.19169

- Grade: A- (controlled measurement, Apple Silicon)
- Bucket: apple. The apple memory cliff mechanism exact: compression of active kv pages is a silent 2.5x deployment cliff not a hard oom making headroom essential on unified memory — compression costs 2.5x. Silent cliff. Headroom mandatory.
