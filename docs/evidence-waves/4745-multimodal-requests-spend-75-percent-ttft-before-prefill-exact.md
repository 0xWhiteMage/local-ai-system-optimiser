# Wave: entry 4745 (2026-12-26)

## 4745. half of multimodal-image requests spend 75 percent of their time-to-first-token before llm prefill begins because download normalization and encoding dominate making ttft a pipeline problem not a model problem — production measurement — https://arxiv.org/abs/2505.09999

- Grade: A (production measurement, billions of requests)
- Bucket: serving. The pre-model pipeline dominance: three-quarters of multimodal ttft is input preparation before the model runs making prefill optimization irrelevant for multimodal latency — 75% pre-model. pipeline-bound. ingestion is the wall.
