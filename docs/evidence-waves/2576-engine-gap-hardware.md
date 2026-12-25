# Wave: entry 2576 (2026-12-25)

## 2576. engine performance gap hardware dependent: tensorrt llm advantage over vllm shrinks from a100 to rtx 4090 — same software different ordering magnitude — measurement — https://doi.org/10.66372/jger.v4i1.12
- Grade: A- (controlled measurement)
- Bucket: inference-architecture. The engine comparison results transfer imperfectly across gpus: kernel fusion advantages vary with hardware capability. Engine selection guidance measured on datacenter hardware doesn't directly apply to consumer hardware — validating the project's hardware aware advisory posture.
