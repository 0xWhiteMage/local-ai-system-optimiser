# Wave: entry 3248 (2026-12-26)

## 3248. window attention perplexity spikes precisely when text length surpasses cache size: eviction of initial tokens collapses the softmax denominator — attention sinks are structurally load-bearing — measurement — https://arxiv.org/html/2309.17453v4

- Grade: A (peer-reviewed measurement)
- Bucket: kv-cache. The mechanism behind eviction failures documented: initial tokens carry softmax-normalization weight regardless of semantic content — evicting them breaks attention arithmetic not just memory. Kv eviction policies must account for positional-structural roles, not just attention scores. Explains cascading degradation in eviction-based long-context serving.
