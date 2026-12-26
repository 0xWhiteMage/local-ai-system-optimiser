# Wave: entry 3245 (2026-12-26)

## 3245. swap pressure inflates vllm serving tail latency to 1.87s p95 versus 0.16s with io-aware scheduling: swap activity is a serving tail catastrophe not a marginal cost — measurement — https://journal.kics.or.kr/digital-library/manuscript/file/107925/18%20Youngmi%20Baek%20202512-361-D-RN[latex]2.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The swap-serving interaction quantified: even moderate swap activity multiplies tail latency an order of magnitude — memory headroom is serving qos insurance. Validates the watermark headroom design and capacity-first sizing: a serving host near its memory limit has already lost its tail latency. Swap is not serving capacity.
