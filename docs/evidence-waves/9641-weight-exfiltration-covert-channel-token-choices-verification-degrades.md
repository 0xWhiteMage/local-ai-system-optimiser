# Wave: entry 9641 (2026-12-26)

## 9641. Security analysis across six models 1B-32B: a compromised inference server can leak model weights by encoding payload bits in plausible token choices, hiding within benign numerical nondeterminism — and verification schemes that forgive nondeterminism-consistent tokens degrade sharply when the adversary controls the prompt distribution, because engineered high-entropy prompts widen the admissible token set, roughly doubling leaked bits per token and cutting the anti-exfiltration slowdown from over 200x to 60-118x. GPU nondeterminism is not just a reproducibility problem: it is cover traffic for weight theft, and defences calibrated on benign traffic are adversarially manipulable. https://arxiv.org/abs/2608.23375

- Grade: A-
- Bucket: security-privacy
