# Wave: entry 4813 (2026-12-26)

## 4813. moving the prefill-decode handoff boundary earlier than the last layer reduces kv transfer volume and queuing because layer-partial transfer overlaps computation making the binary boundary suboptimal — measurement — https://arxiv.org/abs/2612.07221

- Grade: B+ (controlled measurement)
- Bucket: serving. The boundary flexibility: the prefill-decode split need not be at the final layer making disaggregation granularity a tunable not a fixed architecture — boundary movable. transfer reduced. design space widened.
