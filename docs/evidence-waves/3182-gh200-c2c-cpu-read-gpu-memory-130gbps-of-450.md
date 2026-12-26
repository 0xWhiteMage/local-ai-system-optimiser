# Wave: entry 3182 (2026-12-26)

## 3182. cpu reads of gpu memory across nvlink c2c reach only 130 of 450 theoretical gb/s with 2-3x latency penalty: coherent access is a fraction of link capacity — measurement — https://dl.acm.org/doi/full/10.1145/3723851.3723853

- Grade: A- (peer-reviewed measurement)
- Bucket: hardware. The c2c reality-gap quantified: coherent memory access across the interconnect delivers under a third of nominal bandwidth — spec-sheet c2c numbers describe the link not the achievable access. Cross-pool memory access is expensive even on coherent interconnects: locality still governs. Validates the zero-sum bandwidth and placement findings on unified architectures.
