# Wave: entry 4078 (2026-12-26)

## 4078. external measurement of a live vllm server on gb10 confirms decode reads all weights per token at 226 gb/s achieving 83 percent of memory spec: decode-streams-weights validated on production stack — measurement — https://arxiv.org/html/2611.29915

- Grade: A+ (peer-reviewed external measurement on gb10)
- Bucket: dgx. The decode memory model validated end-to-end on gb10: passive observation of a production vllm server confirms each token reads the full weight memory plus kv cache at near-peak bandwidth making decode exactly the bandwidth-bound workload the doctor assumes — the theory is the reality. Decode is weight streaming. Bandwidth is throughput.
