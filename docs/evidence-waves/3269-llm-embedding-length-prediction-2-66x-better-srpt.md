# Wave: entry 3269 (2026-12-26)

## 3269. recycling the model's own embeddings predicts remaining output length with 2.66x lower error than bert-based prediction, enabling practical srpt scheduling — measurement — https://proceedings.iclr.cc/paper_files/paper/2025/file/9eb8b5ccb0de594a16548f7c058fdadf-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The scheduling-prediction barrier partially broken: the model knows more about its output length than external predictors — internal state carries length information. Yet prediction-based scheduling still requires memory-overhead-aware preemption limits: even with better predictions the systems constraints dominate. Scheduling remains engine-owned but the accuracy ceiling moved.
