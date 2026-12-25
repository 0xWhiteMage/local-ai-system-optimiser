# Wave: entry 1793 (2026-12-25)

## 1793. tensor parallelism communication volume becomes prohibitive at long sequences — allreduce scales with prefill plus decode length while pipeline stays linear and predictable — communication pattern measurement — https://arxiv.org/html/2507.14392v1
- Grade: A- (systematic measurement)
- Bucket: parallelism. TP's communication scaling law: two allreduces per layer per decode step, volume growing with sequence length — long-context serving multiplies the interconnect tax per token. Context length is a parallelism-strategy variable: the right topology at 2k context is wrong at 128k. Corroborates the gb10 no-gpudirect finding: interconnect-constrained hardware suffers exactly where the field is heading.
