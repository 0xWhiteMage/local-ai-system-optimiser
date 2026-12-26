# Wave: entry 4651 (2026-12-26)

## 4651. cpu-driven page migration solutions often misidentify warm pages as hot while hardware cxl profiling identifies pages 47 percent hotter offering 14 percent higher performance making hotness detection accuracy the tiering bottleneck — measurement — https://tianyin.github.io/pub/m5.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The tiering accuracy limit: software hotness sampling confuses warm with hot pages wasting migration bandwidth on wrong pages making hardware-assisted identification the correct mechanism — 47 percent hotter. software misidentifies. accuracy limits.
