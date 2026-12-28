# Wave: entry 9909 (2026-12-26)

## 9909. FlexNPU measurement on a 384-card Ascend 910C deployment of DeepSeek-R1: static prefill-decode disaggregation reduces phase interference but introduces resource imbalance and unnecessary data movement — the static split is mismatched to shifting workload phase mix. Dynamic phase-aware PD co-location through a user-space virtualization layer improves throughput over static disaggregation by 5.15 and 26.33 percent while introducing NO measurable inference overhead versus direct passthrough. The disaggregation decision is not binary but continuous: prefill is compute-intensive while decode is memory-bandwidth-bound, so the optimal resource split moves with the serving mix, and any static point strands complementary capacity. Virtualization overhead at the API-interposition layer is below measurement threshold — control planes can be inserted without data-plane cost when interposition avoids the compute path. https://arxiv.org/abs/2606.04415

- Grade: A-
- Bucket: memory-hierarchy
