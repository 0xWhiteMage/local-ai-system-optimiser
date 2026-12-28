# Wave: entry 10018 (2026-12-26)

## 10018. QuickGameBench real-time evaluation of 18 AI systems on 20 one-minute browser games played through the same screen and controls without pausing, against a five-person human panel: humans average 0.793 clearing 72 percent of runs; the strongest AI system reaches 0.605 — nearly 34x higher than the SAME model inside a turn-based harness at 0.018. Every API and local-GPU harness scores at most 0.126, with fast local open models WITHOUT reasoning (0.126) beating slower frontier APIs (0.105). Real-time capability is a different ordering than benchmark capability: when the clock runs during thinking, reasoning depth becomes a cost and latency dominates. The harness determines the measurement more than the model does — a 34x swing on identical weights. Paused-environment benchmarks measure a capability that does not exist in deployment for robotics, live software, or any clocked domain, and the correct model choice inverts under real-time constraints. https://arxiv.org/abs/2612.40075

- Grade: A
- Bucket: measurement-validity
