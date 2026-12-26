# Wave: entry 5586 (2026-12-26)

## 5586. alternative collective implementations achieve 1.86x tensor parallel speedup over nccl at low concurrency falling to 1.04-1.09x at high concurrency because benefits concentrate in small messages making nccl replacement a low concurrency optimization — controlled measurement — https://puretensor.ai/papers/PT-R-2026-004_Distributed_Inference_on_Workstation_Blackwell_Part_1_v1.0.pdf

- Grade: A- (controlled measurement)
- Bucket: serving-evidence. The collective optimization window: nccl alternatives win only at small messages low concurrency making concurrency the determinant — measured.
