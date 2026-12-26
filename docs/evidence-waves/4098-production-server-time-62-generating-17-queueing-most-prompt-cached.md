# Wave: entry 4098 (2026-12-26)

## 4098. production inference server time decomposes as 62 percent generating 16 percent prefill 17 percent queueing with average 130k prompt tokens but only 18.8k computed: prefix cache hit means most prompt is never processed — measurement — https://avelin.ai/lab/where-the-time-of-long-context-requests-goes/where-the-time-of-long-context-requests-goes.pdf

- Grade: A (production measurement)
- Bucket: serving. The production time decomposition measured: generation dominates serving time while cache hits eliminate most prefill compute making decode optimization the primary production lever and prefix caching the dominant prefill optimization — production serving is decode plus cache. Most prompts are already computed. Serving time is generation time.
