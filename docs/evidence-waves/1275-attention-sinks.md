# Wave: entry 1275 (2026-12-24)

## 1275. attention sinks: initial tokens are critical regardless of content — position bias not semantics; window attention collapses perplexity without them — streamingllm iclr — https://proceedings.iclr.cc/paper_files/paper/2024/file/5e5fd18f863cbe6d8ae392a93fd271c9-Paper-Conference.pdf
- Grade: A (peer-reviewed, mechanism validated with substitution experiments)
- Bucket: kv-eviction. Why naive window attention fails: models attention-sink on initial tokens regardless of their content — substituting linebreaks preserves the effect — because removing them destroys the softmax denominator distribution. KV eviction must preserve sink tokens: even a few initial tokens enable streaming to 4M+ tokens at 22.2x memory reduction. Eviction policy correctness is a model-behavior question, not just a systems one.
