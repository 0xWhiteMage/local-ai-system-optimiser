# Wave: entry 5005 (2026-12-26)

## 5005. model weight loading takes 0.5-5 seconds across 1.8-16b models even with warm buffer cache making cold start weight transfer significant even without disk io — measurement — https://arxiv.org/abs/2606.07362

- Grade: A- (peer-reviewed measurement, MLSys)
- Bucket: serving-evidence. The warm loading floor: even memory-cached weights cost seconds to transfer to gpu making cold start irreducibly transfer-bound — pcie-bound. measured.
