# Wave: entry 3448 (2026-12-26)

## 3448. oom kills begin when memavailable still shows 253mb free while actual droppable-cache-based availability is only 21mb: the standard availability metric overestimates by an order of magnitude under pressure — measurement — https://lists.openwall.net/linux-kernel/2016/02/12/540

- Grade: B+ (upstream kernel measurement)
- Bucket: linux-memory. The availability-metric gap documented: cached includes non-freeable shared memory while the estimate assumes worse-than-actual reclaim — even the improved metric misreads pressure. Memory monitoring built on memavailable trips late. Validates psi as the honest signal: capacity numbers are estimates not measurements.
