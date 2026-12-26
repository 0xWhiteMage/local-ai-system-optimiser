# Wave: entry 4273 (2026-12-26)

## 4273. mysql maximum latency varies from 57ms to 4702ms across iterations due to hugepage allocation unpredictability: hugepage latency spikes are severe and unpredictable making production latency unreliable — measurement — https://apanwariisc.github.io/publications/asplos-2018-illuminator/illuminator-asplos18.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The hugepage latency variance quantified: maximum latency varies 80x across identical runs making hugepage-induced latency unpredictable and unreliable — hugepage latency is random. Spikes are severe. Production is affected.
