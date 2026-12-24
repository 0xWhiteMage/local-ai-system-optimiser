# Wave: entry 1573 (2026-12-24)

## 1573. token-by-token streaming multiplies protocol overhead: incremental delivery fragments responses into many small packets each carrying full header overhead — network traffic analysis — https://arxiv.org/html/2510.11269
- Grade: A- (network-measurement analysis)
- Bucket: streaming. Streaming's bandwidth cost: token-at-a-time delivery fragments responses into small packets with cumulative IP/TCP/TLS header overhead substantially inflating total traffic volume versus batch delivery. Interactive streaming trades bandwidth for perceived latency — the responsiveness users feel is paid in wire overhead.
