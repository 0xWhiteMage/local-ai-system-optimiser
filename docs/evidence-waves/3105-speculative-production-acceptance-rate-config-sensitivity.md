# Wave: entry 3105 (2026-12-26)

## 3105. production speculative decoding acceptance and benefit depend on speculation length configuration with no universally best length: dynamic per-request length adjustment reduces latency up to 3.2x — production measurement — https://arxiv.org/html/2406.14066v2

- Grade: A- (peer-reviewed production measurement)
- Bucket: serving. The static-configuration failure for speculation quantified: fixed speculation length loses to dynamic because both system load and per-request speculatability vary — the optimum moves continuously. Explains speculative decoding disappointment reports: they are static-config measurements of a dynamic problem. Serving features need runtime adaptation, not configuration.
