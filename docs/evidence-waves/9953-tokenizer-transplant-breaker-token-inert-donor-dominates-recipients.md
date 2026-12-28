# Wave: entry 9953 (2026-12-26)

## 9953. Tokenizer-transplantation security analysis across 65 base-donor pairs: training-free transplant operators reuse embedding coefficients geometrically asymmetric between donor and base — a single planted embedding row written into public donor weights stays INERT while the donor generates yet dominates the base output once transplanted. The same Gem2-2B donor realizes the planted token in 15 recipients spanning six model families and up to 120B total parameters, most retaining clean-transplant utility on standard benchmarks; the implant survives weight merging, and LoRA fine-tuning suppresses it primarily on prompts matching the training distribution. Model composition is an unvalidated trust boundary: benchmark validation on recipients cannot see the implant because benchmarks never trigger the planted direction — the malicious payload is behaviorally invisible until activated. Open-weight supply-chain security requires structural validation of transplant geometry, not just behavioral evaluation of the composed model. https://arxiv.org/abs/2601.00065

- Grade: A
- Bucket: security-privacy
