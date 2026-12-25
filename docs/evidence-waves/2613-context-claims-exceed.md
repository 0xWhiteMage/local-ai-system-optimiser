# Wave: entry 2613 (2026-12-25)

## 2613. claimed context lengths exceed effective lengths universally: no tested model maintains baseline performance at its advertised context — ruler benchmark across 13 tasks — measurement — https://arxiv.org/html/2404.06654v2
- Grade: A (peer-reviewed measurement)
- Bucket: inference-architecture. The context window marketing gap quantified: models claiming 32k to 1m context universally degrade well before their claims — effective context is a fraction of advertised. Needle retrieval passes while real tasks fail. User facing guidance: provision memory for the context you need but expect quality degradation before the window fills — long context memory allocation buys less than the numbers suggest.
