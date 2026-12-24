# Wave: entry 1756 (2026-12-24)

## 1756. kv quantization goodput inversion is capacity-mediated: fp8 fills memory earlier, evicting reusable prefixes and forcing re-prefill; deeper 4-bit ultraquant wins 209 vs 168 slo-qualified requests on production-derived claude code traces — emnlp industry measurement — https://aclanthology.org/2026.emnlp-industry.161.pdf
- Grade: A (production-trace replay, peer-reviewed industry track)
- Bucket: kv-cache. The KV-quantization evaluation frame corrected: quality-perplexity comparisons miss the systems effect — capacity is what matters because evicted prefixes cost re-prefill compute. FP8's speed advantage inverts under memory pressure exactly because it is shallower. Quantization depth must be evaluated at the admission-control layer, not the decode layer — the correct comparison metric is SLO-qualified goodput on realistic traces.
