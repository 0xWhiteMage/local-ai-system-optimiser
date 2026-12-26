# Wave: entry 3686 (2026-12-26)

## 3686. kernel samepage merging incurs a datacenter tax significant enough to degrade co-running application performance hindering wider deployment: memory savings cost neighbors — measurement — https://www.usenix.org/system/files/atc25-ji.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The ksm interference documented at hyperscale: deduplication scanning consumes cpu that latency-sensitive neighbors need — the memory saving is real but the bill is paid by co-located work. Page comparison and checksum consume 55 percent of ksm cpu. Another shared-resource externality in memory management.
