# Wave: entry 9912 (2026-12-26)

## 9912. Edge-LLM digital-twin measurement across three days of Azure traces with latency profiles measured on laptop, server-slice, and cloud GPUs: when another job slows the edge GPU, in-flight requests gained NO extra SLO misses in any of 18 runs although up to 38 were in flight — the hypothesized victims were unharmed. The harm concentrated in requests admitted BEFORE the slowdown alarm (18.8 extra misses per run), so the rescue mechanism moving in-flight requests to the cloud moved NOTHING at any budget: the intervention targeted the wrong causal cohort. Pre-mortem causal decomposition matters more than intervention sophistication — an elaborately budgeted rescue built on a wrong causal model is worthless at every budget. Harm attribution must be measured cohort-by-cohort against paired counterfactual runs before engineering mitigations; intuition about which requests suffer is unreliable even in simple queueing systems. https://arxiv.org/abs/2612.19471

- Grade: A
- Bucket: measurement-validity
