# Wave: entry 10014 (2026-12-26)

## 10014. OUTLETS measurement in saturated disaggregated LLM serving: the latent representations produced by speculative-decoding draft decoders already encode signals predictive of generation length — the information needed for length-aware scheduling is computed anyway for speculation and needs only a lightweight regression head to read out. External proxy predictors add latency and lose fidelity; internal shallow probes miss trajectory information. Repurposing the speculative backbone achieves lower prediction error than evaluated dedicated methods, and standard scheduling policies using the predictions prioritize shorter requests and balance decoding instances, cutting short-request P99 latency by 34.8 percent with NO additional hardware. Heavy-tailed output lengths make provisioning a prediction problem, and the prediction was already inside the serving computation. Tail-latency gains at this magnitude usually cost capacity — here they cost only the recognition that two seemingly separate systems functions (speculation and scheduling) share one information source. https://arxiv.org/abs/2609.01068

- Grade: A
- Bucket: memory-hierarchy
