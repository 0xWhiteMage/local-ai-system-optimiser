# Wave: entry 4019 (2026-12-26)

## 4019. peak serving memory exceeds steady kv cache arithmetic by 31 percent from transient allocations: memory fitting calculations based on cache size alone underpredict requirements — measurement — https://arxiv.org/abs/2611.37273

- Grade: A- (controlled measurement)
- Bucket: kv-cache. The memory peak transient documented: capacity arithmetic must include transient activation and kernel allocations beyond steady-state cache — peak not steady memory determines fit. Memory capacity is peak-determined. Fits fail at transient spikes invisible in steady arithmetic.
