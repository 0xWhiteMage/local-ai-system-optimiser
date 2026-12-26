# Wave: entry 3063 (2026-12-26)

## 3063. host cpu colocation harms llm serving not through slower gpu kernels but by amplifying tails in cpu-side serving stages before gpu submission: unprotected nginx colocation degrades decode measurably — measurement — https://arxiv.org/html/2609.05425v1

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The interference-path correction: cpu noise hits the serving pipeline before the gpu ever sees work — tokenization, scheduling, networking — so gpu-side metrics look healthy while user latency degrades. Replicates and mechanisms the cpu-interference finding: system quietness is a performance feature because the cpu path is in the critical path of every token. Protection belongs at the os level on the serving stages.
