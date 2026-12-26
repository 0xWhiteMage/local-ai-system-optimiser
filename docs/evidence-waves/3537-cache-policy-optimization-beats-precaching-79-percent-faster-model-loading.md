# Wave: entry 3537 (2026-12-26)

## 3537. optimizing kernel page-cache policy for model loading outperforms precaching the entire model into memory by 37 percent and native loading by 79 percent: cache intelligence beats cache capacity — measurement — https://www.usenix.org/system/files/fast26-liu-yubo.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The cache-policy-beats-cache-size result documented at usenix fast: prefetch-aware eviction outperforms brute-force memory dedication — even unlimited memory is slower than correct policy. Memory is a policy resource not just a capacity resource. Reinforces the theme that memory-system intelligence dominates memory-system size.
