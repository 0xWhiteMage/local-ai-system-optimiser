# Wave: entry 2794 (2026-12-26)

## 2794. attention sink phenomenon: keeping initial tokens kv recovers window attention performance — softmax prevents zero attention so initial tokens absorb excess — streamingllm stable to 4 million tokens — iclr — https://arxiv.org/html/2309.17453v3

- Grade: A (peer-reviewed, foundational)
- Bucket: kv-cache. The foundational eviction finding: naive window attention collapses when text exceeds cache because the first tokens serve as attention sinks regardless of semantic importance — eviction policy must preserve them structurally. Cache eviction is not recency — it is attention-weighted structural importance, and the initial positions are load-bearing.
