# Wave: entry 1121 (2026-12-24)

## 1121. rtx 5090 +300 core offset: 3.1 percent more throughput on 12 w less power; pinning min=max costs 95 w idle — c2h2 controlled gist — https://gist.github.com/c2h2/7ef1caa78951aced0d3114f0dd35dfb3
- Grade: B+ (controlled interleaved measurements, honest negative results)
- Bucket: clocking-evidence. Careful RTX 5090 measurement: +300 core offset yields 148.45 vs 143.95 tok/s while drawing 12W LESS — the undervolt effect reached from the clock side since millivolt control is unavailable. Two operationally critical negatives: pinning min=max clocks costs ~95W at idle versus 17W unpinned (never persist that), and clock pinning cannot produce constant frequency under load so derived mV figures are fiction. Validates ceiling-only clock management.
