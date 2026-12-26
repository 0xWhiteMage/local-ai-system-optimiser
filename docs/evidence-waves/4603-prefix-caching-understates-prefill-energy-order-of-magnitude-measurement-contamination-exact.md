# Wave: entry 4603 (2026-12-26)

## 4603. repeated identical prompts turn every post-warmup prefill into a kv-cache hit understating prefill energy by more than an order of magnitude making energy measurements without cache control invalid — measurement — https://arxiv.org/html/2605.11999v2

- Grade: A- (controlled measurement methodology)
- Bucket: serving. The measurement contamination documented: most prefill energy numbers in the literature may be order-of-magnitude wrong because prefix caching turns prefill into cache hits — prefill energy contaminated. 10x error. Methodology critical.
