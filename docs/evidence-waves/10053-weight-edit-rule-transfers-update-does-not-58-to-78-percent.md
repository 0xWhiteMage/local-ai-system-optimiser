# Wave: entry 10053 (2026-12-26)

## 10053. Cross-task weight-space programming evaluation on SmolVLA and X-VLA robot policies across LIBERO and Meta-World: the editing RULE and the edited UPDATE have different transferability — under camera rotation the policy succeeds in 59.6 percent of trials before editing and only 58.0 percent with an update copied from other tasks, but running the same PROGRAM on each task own images raises success to 77.7 percent. One joint edit per visual change improves seven of eight settings, though success falls on clean images in three — adaptation costs generality. Under blur, a single edit restores 21 of 32 lost successes while retaining all 32 clean-image successes. Repair is program-reusable but not artifact-reusable: the knowledge is in the editing procedure, not its output, so deployment must carry the program plus per-context inputs rather than patched weights. Weight-update transferability cannot be assumed from rule correctness — each deployment context needs its own measurement even when the rule is universal. https://arxiv.org/abs/2612.41035

- Grade: A-
- Bucket: correctness-validation
