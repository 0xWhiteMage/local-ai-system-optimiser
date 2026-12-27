# Wave: entry 9459 (2026-12-26)

## 9459. Serving cold-start evidence: even after model weight loading is reduced to seconds, CUDA graph capture still takes tens of seconds to minutes and often dominates startup — graphs cannot be naively serialized because they embed device addresses in kernel arguments and lazily loaded kernel code; the cold-start bottleneck has shifted from weights to graph materialization in capture-dependent engines. https://arxiv.org/abs/2604.06664

- Grade: A-
- Bucket: measurement-validity
