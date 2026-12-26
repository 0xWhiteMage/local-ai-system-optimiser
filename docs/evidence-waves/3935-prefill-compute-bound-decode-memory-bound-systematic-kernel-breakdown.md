# Wave: entry 3935 (2026-12-26)

## 3935. systematic kernel-level roofline characterization confirms prefill is fundamentally compute-bound while decode is memory-bound across gpu generations: the phase dichotomy is structural — measurement — https://arxiv.org/abs/2512.01644

- Grade: A- (controlled measurement)
- Bucket: serving. The phase dichotomy replicated with kernel-level breakdown: the prefill/decode resource asymmetry is not an artifact of one engine or model but structural to transformer inference — optimization targeting must be phase-specific. Serving engineering is two different problems sharing hardware. Phase-aware design is mandatory.
