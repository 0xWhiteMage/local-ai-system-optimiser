# Wave: entry 4143 (2026-12-26)

## 4143. batch-1 decode achieves only 27 percent of analytic memory floor on h100 but 81 percent on l4: decode is memory-dominated but not bandwidth-limited on fast gpus — measurement — https://arxiv.org/html/2605.30571

- Grade: A- (cross-gpu measurement study)
- Bucket: serving. The bandwidth utilization gap quantified across gpu tiers: high-bandwidth gpus achieve lower utilization of their memory floor because kernel launch overhead dominates at speed making decode optimization on fast hardware a launch-overhead problem not a bandwidth problem — fast memory exposes slow dispatch. Bandwidth headroom is launch-bound. Decode floor utilization is gpu-tier-inverted.
