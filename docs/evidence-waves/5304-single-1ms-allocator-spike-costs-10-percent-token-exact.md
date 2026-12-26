# Wave: entry 5304 (2026-12-26)

## 5304. a tensor library makes 2400 allocations per forward pass and a single 1ms allocator spike costs 10 percent of a token at 100 tokens per second making allocation jitter first order — measurement — https://gilli.dev/programming/2025/08/28/why-i-ditched-malloc.html

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The allocator jitter sensitivity: decode budgets are milliseconds making malloc spikes directly visible in token latency — measured. validates pooled allocation designs.
