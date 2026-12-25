# Wave: entry 2266 (2026-12-25)

## 2266. optimal speculative draft length is batch-dependent: longer drafts win at low batch memory-bound, dl=1 preferred at high batch compute-bound — crossover mapped — https://arxiv.org/html/2604.09557v2
- Grade: A- (systematic benchmark)
- Bucket: serving-config. The speculative-depth tuning answer: there is no fixed optimum — the right draft length slides from deep to shallow as concurrency rises because verification cost becomes real compute. Speculative decoding is two different techniques at different concurrency regimes. Static configuration is wrong somewhere always — adaptive depth or workload-matched fixed choice required.
