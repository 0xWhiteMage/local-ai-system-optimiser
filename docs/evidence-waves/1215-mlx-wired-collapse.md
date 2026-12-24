# Wave: entry 1215 (2026-12-24)

## 1215. mlx wired-limit interaction collapses decode 55 to 12 tok/s when allocations near residency capacity; clearing the limit mid-decode recovers 5x immediately — omlx issue 5996 — https://github.com/jundot/omlx/issues/5996
- Grade: B+ (controlled in-production recovery test, memory accounting verified identical)
- Bucket: apple-memory. Direct production corroboration of the residency-collapse failure mode on Apple Silicon: mlx_lm's automatic wired-limit setting interacts with per-command-buffer residency sets such that ~1GB stays non-resident — each of ~19 command buffers per token then spends 4ms in kernel submission. Clearing the wired limit mid-decode: 13 to 68 tok/s immediately. Wired-limit policy is a first-order decode variable on near-capacity Apple systems — supporting the macgpu design's careful threshold handling.
