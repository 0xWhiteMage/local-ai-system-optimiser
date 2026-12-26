# Wave: entry 3122 (2026-12-26)

## 3122. kv cache overtakes model weights at 17k context and reaches 62.2 percent of footprint at 128k while compute buffers hit 8.6gb: memory composition inverts with context length — edge measurement — https://doi.org/10.1145/3857372

- Grade: A- (peer-reviewed measurement)
- Bucket: memory-internals. The footprint anatomy quantified: at short context memory is weight-dominated and static, at long context kv-and-scratch dominated and request-dependent — capacity planning must model context, not just model. Explains oom surprises in long-context deployment: the footprint is not the spec-sheet model size. Memory capacity is a function of usage, not just model choice.
