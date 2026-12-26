# Wave: entry 3674 (2026-12-26)

## 3674. full prefill causes 48 percent decode slowdown while append prefill causes only 2 percent: multi-turn cached prefill is an order of magnitude less interfering making blanket disaggregation unnecessary — measurement — https://arxiv.org/abs/2603.13358

- Grade: B+ (controlled measurement)
- Bucket: serving. The prefill-interference heterogeneity documented: the core assumption behind disaggregation is wrong for multi-turn workloads because most prefill is append not full — physical isolation wastes capacity for the dominant case. Interference grows to 3-4x at 32k for full but stays below 25 percent for append. Architecture should distinguish prefill types.
