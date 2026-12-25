# Wave: entry 2612 (2026-12-25)

## 2612. quantized all reduce accelerates tensor parallel communication up to 3.18x: communication compression orthogonal to model quantization — measurement — https://arxiv.org/pdf/2412.04964v2.pdf
- Grade: B+ (controlled measurement)
- Bucket: inference-architecture. Communication itself can be quantized: the collective payload compressed independently of model weights. Tp overhead is partially an engineering artifact not a floor — but implementation lives in the engine and communication libraries. Engine and runtime evolution continues shifting the parallel deployment optimum.
