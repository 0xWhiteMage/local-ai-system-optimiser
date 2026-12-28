# Wave: entry 9872 (2026-12-26)

## 9872. Osprey analysis of speculative-decoding deployment: the speedup is fragile because drafters are trained against a narrow distribution for a single target model, and their acceptance rate collapses under workload shifts — a striking inversion of modern LLM development, where target models are valued precisely for broad generalization acquired through pretraining, while the acceleration layer around them is point-fit to one distribution. Existing recipes are target-specific in two ways: the drafter consumes the target hidden states and is distilled on target logits, so both training and architecture bind to one model. The measured speedup of speculative decoding in benchmark conditions is a best-case: deployment workload diversity degrades acceptance monotonically with distribution shift, and the degradation is silent because latency rather than accuracy bears the cost. Speedup claims need workload-shift robustness evaluation before they mean anything operationally. https://arxiv.org/abs/2609.09338

- Grade: A-
- Bucket: measurement-validity
