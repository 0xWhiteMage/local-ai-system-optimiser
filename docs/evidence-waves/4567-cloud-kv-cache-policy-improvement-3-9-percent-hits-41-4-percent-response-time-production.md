# Wave: entry 4567 (2026-12-26)

## 4567. improved kv cache eviction policy increases cache hits 3.9 percent and improves mean response time up to 41.4 percent on production traces at large cloud provider — production measurement — https://nllqi2fkfy-prod.usenix.org/system/files/atc25-wang-jiahao.pdf

- Grade: A- (production measurement, USENIX ATC)
- Bucket: serving. The eviction policy production value quantified: small hit-ratio improvements yield outsized latency gains because cache hits eliminate prefill entirely — 3.9 percent hits give 41 percent latency. Nonlinear payoff. Production validated.
