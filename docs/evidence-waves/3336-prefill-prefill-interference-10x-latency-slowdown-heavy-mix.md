# Wave: entry 3336 (2026-12-26)

## 3336. light prefill latency increases 2x with 7 concurrent light prefills 8x with 63 and over 10x when mixed with heavy prefill requests: interference is type-dependent — measurement — https://dl.acm.org/doi/pdf/10.1145/3732941

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The interference matrix quantified: prefill-prefill mixing is the worst case — long prompts monopolize compute exactly when short prompts could have been fast. Decode-decode mixing causes mutual throughput interference while prefill-decode interference is the documented stall pattern. Serving latency is a function of the mixture composition not just the load level.
