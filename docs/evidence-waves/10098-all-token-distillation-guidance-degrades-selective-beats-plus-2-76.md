# Wave: entry 10098 (2026-12-26)

## 10098. Controlled comparison of on-policy self-distillation variants across four models from three families: persistent all-token teacher guidance DEGRADES training in math RL — unnecessarily constraining non-critical tokens and reinforcing biases induced by privileged context unavailable at inference. Selective application — forward KL on critical spans, reverse KL on error spans, transitioning to pure RL after a short phase — improves mean accuracy, raising Qwen3-8B by an absolute 2.76 percent across math benchmarks. More supervision is not more learning: dense token-level guidance is partly noise-injection at non-critical positions and partly leakage of context the student will not have. The uniform-application default in distillation practice wastes most of the signal — consistent with the 5-percent-of-tokens-carry-90-percent-of-gradient evidence — while actively harming the remainder. Training-intervention evaluations must ablate application density: results reported only at full density cannot distinguish the helpful fraction from the harmful one. https://arxiv.org/abs/2605.10194

- Grade: A-
- Bucket: correctness-validation
