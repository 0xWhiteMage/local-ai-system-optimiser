# Wave: entry 3076 (2026-12-26)

## 3076. dense decode streaming from host memory never pays: every token reads every weight so non-resident fractions cross pcie every token — offload value is workload-class dependent — analysis with measurement — https://github.com/hyukudan/tierstream

- Grade: B (controlled measurement with mechanism)
- Bucket: decode-physics. The offload economics boundary mapped: moe with hot expert sets can pay (95-98 percent cache hits) because most bytes stay resident; dense cannot because bytes-per-token is the whole model. The offload decision is arithmetic, not preference: compare bytes-crossed-per-token against pcie bandwidth. Replicates the first-principles model — capacity expansion always trades bandwidth.
