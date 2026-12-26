# Wave: entry 4912 (2026-12-26)

## 4912. temporary compute buffers scale with context reaching 8.6gb and 29.5 percent of footprint at 128k tokens making engine scratch memory a hidden long-context cost — measurement — https://doi.org/10.1145/3857372

- Grade: A- (peer-reviewed measurement)
- Bucket: serving-evidence. The hidden buffer cost: compute scratch memory is nearly a third of long-context footprint making memory estimates that count only weights plus kv wrong by 40 percent — hidden. measurement correction.
