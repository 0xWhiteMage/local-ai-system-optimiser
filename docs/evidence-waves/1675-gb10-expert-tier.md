# Wave: entry 1675 (2026-12-24)

## 1675. expert tiering on gb10 measured end-to-end: single-copy expert placement decodes a 188gb model at 30 tokens per second on 128gb unified memory, with gb10 memory paths microbenchmarked — expert tiering study — https://arxiv.org/abs/2612.15161
- Grade: A (systematic measurement on target hardware)
- Bucket: gb10-measurement. Direct GB10 serving evidence: expert-tiered MoE serving reaches 30 tok/s for a model exceeding memory by 47%, with the win coming from single-copy placement plus next-layer routing prediction. Also quantifies GB10's memory path hierarchy with purpose-built microbenchmarks. Engine-level innovation building on OS primitives — validates both the unified-memory bandwidth analysis and the scope discipline: the tiering is engine-owned, the memory health is project-owned.
