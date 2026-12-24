# Wave: entry 1436 (2026-12-24)

## 1436. llm serving replicas take 2-10 minutes to start making reactive autoscaling structurally late: lookahead reduces slo violations 53 to 0.5 percent — decomposed measurement — https://www.computer.org/csdl/proceedings-article/cloudcom/2026/463500a125/2lzk0YMFQsM
- Grade: A (controlled factor decomposition, production-derived workloads, real-cluster validation)
- Bucket: serving-economics. Why inference autoscaling can't be reactive: multi-gigabyte model loads make replica startup 2-10 minutes — demand arrives in seconds. Decomposed measurement shows startup-delay lookahead alone is the single largest factor (14x violation reduction), and token-aware (not request-rate) demand tracking matters because KV pressure degrades TTFT more than request rate at matched throughput. Validated on real Kubernetes: 63.5%→3.7% violations.
