# Wave: entry 4602 (2026-12-26)

## 4602. mysql read request maximum latency varies from 57ms to 4702ms across iterations because hugepage allocation stalls on unmovable pages during migration versus 16-156ms with unmovable-page elimination — measurement — https://apanwariisc.github.io/publications/asplos-2018-illuminator/illuminator-asplos18.pdf

- Grade: A- (peer-reviewed measurement, ASPLOS)
- Bucket: linux-memory. The hugepage latency variance quantified: allocation stalls cause 80x variance in tail latency making thp a tail-latency lottery on fragmented systems — 57 to 4702ms. 80x variance. Unmovable pages cause.
