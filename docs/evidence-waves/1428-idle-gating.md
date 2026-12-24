# Wave: entry 1428 (2026-12-24)

## 1428. gpu idle power gating works only when no model is loaded: loading a model raises per-gpu idle 18w — multi-gpu server characterization — https://par.nsf.gov/servlets/purl/10191244
- Grade: A- (controlled measurement)
- Bucket: idle-power. The mechanism behind execution-idle: GPUs DO power-gate effectively when truly empty (~10W) — but loading an inference model raises idle to ~28W and each additional loaded GPU adds ~18W. The idle penalty is model residency, corroborating the CUDA-context parking tax from the systems direction: the cost is being ready, not working.
