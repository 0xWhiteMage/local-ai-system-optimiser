# Wave: entry 1376 (2026-12-24)

## 1376. prefill compute saturates gpus at a few hundred tokens: chunking loses nothing because the excess was already waste — sarathi-serve insight — https://doi.org/10.1145/3759441.3759444
- Grade: A (peer-reviewed)
- Bucket: serving. Why chunking works mechanistically: prefill saturates GPU compute at just a few hundred tokens — longer prefills add no compute efficiency, they only monopolize iterations. The 'overhead' of splitting is nearly zero because the units being split were already oversized. Saturation thresholds make big-monolithic-vs-small-interleaved a false tradeoff.
