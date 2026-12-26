# Wave: entry 4695 (2026-12-26)

## 4695. cuda graphs improve decode latency 1.26x on h100 but only 1.03x on l4 because launch overhead is visible only when kernels finish fast making graph benefit inversely proportional to bandwidth limitation — measurement — https://arxiv.org/html/2605.30571

- Grade: B+ (controlled measurement, 44-cell study)
- Bucket: gpu. The launch tax visibility condition: cpu dispatch overhead matters only on fast gpus where kernels are short making cuda graphs a high-end optimization irrelevant on bandwidth-bound hardware — 1.26x h100. 1.03x l4. hardware-conditional.
