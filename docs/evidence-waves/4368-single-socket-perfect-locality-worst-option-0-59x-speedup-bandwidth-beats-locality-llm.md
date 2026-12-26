# Wave: entry 4368 (2026-12-26)

## 4368. single-socket execution with perfect locality is the worst numa option at 0.59x slowdown in 143 of 144 configurations because it sacrifices half the bandwidth: aggregate bandwidth beats locality for llm inference — measurement — https://arxiv.org/html/2611.07105v1

- Grade: A- (controlled measurement, 144 configs)
- Bucket: numa. The locality inversion for llm inference documented: sacrificing bandwidth for locality is strictly worse making memory bandwidth aggregation the correct policy — locality loses. Bandwidth wins. Interleave-class policies validated indirectly.
