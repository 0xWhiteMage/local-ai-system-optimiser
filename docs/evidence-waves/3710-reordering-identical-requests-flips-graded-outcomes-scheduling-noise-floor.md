# Wave: entry 3710 (2026-12-26)

## 3710. reordering the same requests flips graded outcomes at rates indistinguishable from exactness-breaking features: production scheduling itself is nondeterministic making exactness claims meaningless below the noise floor — measurement — https://arxiv.org/abs/2611.29663

- Grade: B+ (controlled measurement pre-registered)
- Bucket: serving. The scheduling nondeterminism floor documented: batching order affects floating-point reduction order so identical requests produce different outputs depending on what else is running — inference is nondeterministic by construction in production. Fp8 kv flips 3.36 percent of graded outcomes and 54 percent of generated texts. Reproducibility is a batching-isolation property.
