# Wave: entry 4036 (2026-12-26)

## 4036. deterministic top-k eviction converts single below-cutoff steps into irreversible verdicts permanently erasing subtly important tokens: eviction decisions compound as permanent information loss — measurement — https://aclanthology.org/2026.emnlp-main.1642.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: kv-cache. The eviction irreversibility mechanism documented: attention-scored eviction cannot distinguish permanently unimportant from temporarily quiet tokens meaning errors compound across the stream — deterministic eviction is lossy in a way perplexity benchmarks undercount. Eviction quality is recall-shaped. Cache eviction is information destruction.
