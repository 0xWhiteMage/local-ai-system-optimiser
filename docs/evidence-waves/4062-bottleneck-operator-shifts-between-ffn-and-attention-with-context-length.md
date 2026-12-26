# Wave: entry 4062 (2026-12-26)

## 4062. the dominant inference operator shifts between ffn and attention as context length changes: attention quadratic cost overtakes ffn beyond 16k tokens making optimization targets context-dependent — measurement — https://arxiv.org/abs/2512.01644

- Grade: A- (controlled measurement)
- Bucket: serving. The bottleneck migration quantified: typical contexts are ffn-bound while long contexts are attention-bound meaning kernel optimization priorities invert with length — inference optimization is length-conditional. Operator priorities are context-shaped. Long context changes what matters.
