# Wave: entry 4645 (2026-12-26)

## 4645. chunked prefill with 512-token chunks lowers p99 inter-token latency by 40.6 percent at a moderate 16.7 percent increase in median ttft under production traces quantifying the exact latency tradeoff curve — measurement — https://spectrumofresearch.com/index.php/sr/article/download/58/58/119

- Grade: B+ (controlled measurement, production traces)
- Bucket: serving. The chunked prefill tradeoff priced: decode smoothness costs prefill delay in a tunable ratio making chunk size an slo-dependent dial not a fixed optimum — 40 percent tpot for 16 percent ttft. tunable. no free win.
