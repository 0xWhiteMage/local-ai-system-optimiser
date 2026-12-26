# Wave: entry 2703 (2026-12-26)

## 2703. rtx 4090 versus 5090 llama.cpp scoreboard compilation: 5090 generation 300 versus 189 tok/s, perf per rated watt 0.52 versus 0.42 — decode rarely pulls full tgp acknowledged — measurement compilation — https://specpicks.com/reviews/rtx-4090-vs-rtx-5090-local-llm-inference-2026

- Grade: C+ (multi-source measurement compilation)
- Bucket: nvidia-pcie. Cross-source corroboration that newer-generation efficiency gains are bandwidth-driven, not power-driven: the 5090 leads per rated watt despite the 575W rating because decode never approaches the cap — replication of the cap-inertness finding at the generational-comparison level. Flash attention gains are small for generation (188.96 versus 186.21) but large for prompt processing — engine flags affect phases differently, replicating the measure-per-phase requirement.
