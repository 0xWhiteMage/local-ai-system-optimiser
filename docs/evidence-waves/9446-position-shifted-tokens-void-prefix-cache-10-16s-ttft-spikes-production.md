# Wave: entry 9446 (2026-12-26)

## 9446. Agentic cache-void cost measured in production: agents put bit-identical tokens at shifted positions every turn, voiding prefix caches at the first byte of divergence — operators report cache-hit regressions with severe TTFT spikes of 10-16 seconds on unchanged content; RoPE-position coupling is the architectural cause, and MLA factoring (position-free latent plus correctable 64-dim rope key) makes content-addressed caching natural where GQA makes it costly. https://arxiv.org/abs/2605.05696

- Grade: A-
- Bucket: memory-hierarchy
