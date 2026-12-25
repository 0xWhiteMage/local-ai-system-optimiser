# Wave: entry 2656 (2026-12-25)

## 2656. larger sliding windows hurt long context performance: window 128 outperforms 2048 on retrieval tasks because short windows force long term memory training — iclr measurement — https://proceedings.iclr.cc/paper_files/paper/2026/file/80fb1ea680189649aa06bf1bffc36a73-Paper-Conference.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: inference-architecture. Counterintuitive architecture finding: memory saving sliding windows can be too generous — larger windows let the model avoid learning long term memory. Architecture memory tradeoffs are training coupled not purely inference time. Model selection for memory constrained inference interacts with how the model was trained.
