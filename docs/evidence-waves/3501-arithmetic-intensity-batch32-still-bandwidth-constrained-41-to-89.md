# Wave: entry 3501 (2026-12-26)

## 3501. even at batch 32 arithmetic intensity reaches only 41-89 for large models versus machine balance ratios in the hundreds: llm serving is memory-bandwidth constrained at every practical batch size — measurement — https://arxiv.org/html/2507.14397v1

- Grade: A- (peer-reviewed measurement)
- Bucket: decode-physics. The batch-cannot-escape-bandwidth result replicated with intensity arithmetic: quadrupling batch raises intensity less than 2x because kv reads scale with batch too — capacity and bandwidth trade against each other structurally. Serving memory-constrained systems cannot batch their way out. Bandwidth is the binding resource at all scales.
