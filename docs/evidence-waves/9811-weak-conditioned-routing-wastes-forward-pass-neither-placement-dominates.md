# Wave: entry 9811 (2026-12-26)

## 9811. Edge-cloud inference collaboration measurement: the standard design places the routing estimator after the weak edge detector, so the weak forward pass still runs even on frames later offloaded to the cloud — the routing decision costs the very compute it exists to save; a weak-skipping estimator reading raw pixels is about 29x lighter (0.153 vs 4.49 GFLOPs) and outperforms, yet NEITHER placement dominates across the full operating curve as the offload budget varies. Architecture design decisions that seem obviously wasteful are regime-dependent: the right answer flips with the operating point, so any fixed pipeline embeds an implicit bet about where it will be run. Static system design cannot be evidence-free even when one option looks strictly better at one setting. https://arxiv.org/abs/2606.30919

- Grade: A-
- Bucket: measurement-validity
