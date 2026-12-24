# Wave: entry 1355 (2026-12-24)

## 1355. attention sinks are positional not semantic: replacing the first four tokens with linebreaks preserves their dominance — initial tokens stabilize the softmax denominator — streamingllm analysis — https://arxiv.org/html/2309.17453
- Grade: A (peer-reviewed, controlled ablation)
- Bucket: attention-sinks. Why initial tokens matter, settled experimentally: swapping the first four tokens for meaningless linebreaks does NOT reduce their attention dominance — the sink is positional bias, not semantic content. Removing initial tokens collapses the softmax denominator distribution and perplexity explodes. KV eviction must preserve sink positions regardless of content: cache policies ignorant of position-aware importance break models mechanically.
