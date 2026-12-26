# Wave: entry 4595 (2026-12-26)

## 4595. throughput plateau is governed by total active context not batch size alone with increasing output length reducing efficiency because each token attends to progressively longer context — measurement — https://arxiv.org/html/2607.29575

- Grade: B+ (controlled measurement)
- Bucket: serving. The plateau variable corrected: capacity limits depend on input plus generated tokens across the batch making long-generation workloads reach saturation sooner at smaller batches — active context is the variable. Not batch. Output costly.
