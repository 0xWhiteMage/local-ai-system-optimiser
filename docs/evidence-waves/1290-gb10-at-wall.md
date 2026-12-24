# Wave: entry 1290 (2026-12-24)

## 1290. gb10 bandwidth utilization at the wall: bf16-40b achieves 91 percent of spec bandwidth in real decode — nothing wrong, nothing to tune — speedup findings investigation — https://huggingface.co/maci0/Qwen3.6-40B-Claude-4.6-Opus-Deckard-Heretic-Uncensored-Thinking-NVFP4/commit/a3acb415572d085cd64a1745fc95185487c20112
- Grade: B+ (controlled investigation with roofline methodology)
- Bucket: gb10-bandwidth. The 'is something wrong?' investigation answered: bf16-40B decode at 3.15 tok/s against a 3.5 tok/s roofline is 91% of spec bandwidth — effectively at the memory wall. Cross-node tensor parallelism makes it SLOWER for single-stream. When decode already achieves 90%+ of physical bandwidth, no OS tuning can help: the bytes-per-token are the only remaining variable.
