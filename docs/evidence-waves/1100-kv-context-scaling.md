# Wave: entry 1100 (2026-12-24)

## 1100. kv cache quantization error doubles-to-triples from 16k to 64k context — Andrew Rose controlled measurement — https://andrewroseit.com/posts/e21x-kv-cache-error-vs-context-length-4b/
- Grade: B+ (controlled dedicated-rig measurement, pre-registered pass bar, noise-floor repeat)
- Bucket: kv-compression. llama-perplexity at 64K vs 16K context: q4_0 KL divergence grew 2.1x, q8_0 grew 2.9x — both beyond the pre-registered 1.5x threshold — while format ordering held and q8 keys/q4 values stayed clearly better than full q4. KV cache formats must be judged at deployment context length, not short-context benchmarks.
