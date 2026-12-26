# Wave: entry 3942 (2026-12-26)

## 3942. measured energy law across 17250 agentic tasks: decode energy grows quadratically in output length because each token re-reads all prior kv entries — context cost is pc plus c-squared-over-2 — measurement — https://cs.stanford.edu/~vincewu8/neurips-energy-paper.pdf

- Grade: A- (controlled measurement)
- Bucket: serving. The energy decomposition validated at scale: per-call energy decomposes into linear prefill linear decode and quadratic kv-context terms — long generation costs superlinearly more energy per token. Decode energy optimization is context-length optimization. Energy economics are quadratic in generation length.
