# Wave: entry 10080 (2026-12-26)

## 10080. Test-time-scaling measurement on masked diffusion language models: temperature-sampled self-consistency — highly effective for autoregressive models — COLLAPSES generation length and plummets accuracy from 35 to 6 percent on MATH500 with the default diffusion sampler, failing to yield the diversity needed for ensembling. The same scaling technique is beneficial or destructive depending on model class: inference-time methods do not transfer across generation paradigms even when both are transformer language models. A perfect model answer distribution is invariant to unmasking order, so shuffling the generation schedule yields diversity driven by internal disagreement across paths without the accuracy penalty — order-space rather than token-space exploration. Inference-optimisation evidence must name its model class as a load-bearing parameter: the proliferation of decoding methods validated only on autoregressive models produces actively harmful guidance for parallel-generation architectures, exactly the architectures the speed literature is converging on. https://arxiv.org/abs/2612.30508

- Grade: A
- Bucket: measurement-validity
