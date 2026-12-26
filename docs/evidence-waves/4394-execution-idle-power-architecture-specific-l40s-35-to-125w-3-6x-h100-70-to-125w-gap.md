# Wave: entry 4394 (2026-12-26)

## 4394. execution-idle power differs drastically by architecture with l40s jumping 3.6x from 35w deep idle to 125w execution-idle while h100 goes 70 to 125w: context existence costs are gpu-model-specific — measurement — https://arxiv.org/abs/2604.04745

- Grade: A- (production telemetry, 6 architectures)
- Bucket: serving. The execution-idle spread quantified: cuda context cost varies 1.8-3.6x by architecture making idle-power optimization hardware-specific — context cost varies. Architecture determines. Idle is not uniform.
