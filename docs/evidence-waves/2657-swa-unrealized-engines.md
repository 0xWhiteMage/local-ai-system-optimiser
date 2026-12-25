# Wave: entry 2657 (2026-12-25)

## 2657. sliding window attention memory benefit unrealized in serving engines: sglang implementation did not optimize swa memory consumption — same maximum tokens as standard — measurement — https://proceedings.mlr.press/v262/rajput24a.html
- Grade: A- (peer-reviewed measurement)
- Bucket: inference-architecture. Architecture memory savings require engine support: sliding window models can consume identical memory to full attention if the engine doesn't implement windowed kv management. Model architecture advantages are conditional on engine implementation — replication of the implementation dominated performance evidence. Check engine support before counting on architectural memory savings.
