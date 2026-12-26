# Wave: entry 4769 (2026-12-26)

## 4769. hypervisor swapping degrades vm throughput up to 34 percent at low memory limits because guest buffer pages are uselessly swapped while ballooning drops cold file pages nearly free — measurement — https://arxiv.org/pdf/1411.7344

- Grade: B (controlled measurement)
- Bucket: linux-memory. The reclaim victim quality hierarchy: dropping clean file cache is nearly free while swapping anon is expensive making reclaim victim selection the dominant memory-pressure cost — 34% penalty. victim-quality-determined. validated.
