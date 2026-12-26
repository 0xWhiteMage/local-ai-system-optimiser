# Wave: entry 4607 (2026-12-26)

## 4607. chunked prefill improves decode efficiency by up to an order of magnitude because decode tokens share weight fetches with prefill chunks in decode-maximal batches — measurement — https://arxiv.org/html/2308.16369

- Grade: A (peer-reviewed measurement, OSDI)
- Bucket: serving. The chunked-prefill mechanism exact: mixing prefill chunks with decodes amortizes weight reads across both making the batching win multiplicative not additive — 10x decode improvement. Weight sharing. Mechanism documented.
