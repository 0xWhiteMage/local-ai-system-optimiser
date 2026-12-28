# Wave: entry 9964 (2026-12-26)

## 9964. White-box region-level attention-manipulation threat model on open-weight models: cutting attention from the decision region to the harmful request bypasses refusal in several models WITHOUT modifying the prompt, forcing a prefill, training, or adversarial optimization — and for models that resist, attention manipulation during continuation still bypasses refusal, showing attention dynamically maintains refusal beyond the response opening. Safety in open-weight deployment is an inference-time surface, not just a weights property: robustness evaluations against adversarial prompts miss manipulation of the computation itself, and refusal is mechanistically fragile — maintained by attention structure that a white-box operator can sever. Open-weight safety claims evaluated at the prompt level certify nothing about the inference-time attack surface, which is strictly larger and largely unmeasured. https://arxiv.org/abs/2612.39943

- Grade: A
- Bucket: security-privacy
