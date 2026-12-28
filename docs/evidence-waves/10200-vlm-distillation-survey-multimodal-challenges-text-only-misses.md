# Wave: entry 10200 (2026-12-26)

## 10200. First dedicated survey of knowledge distillation for vision-language models: VLMs are expensive to deploy and KD compresses them, but the visual modality introduces challenges text-only distillation does not face — the LLM-distillation literature does not transfer directly. Unified taxonomy along three orthogonal views: knowledge type, teacher accessibility, structural compatibility. Teacher accessibility is a first-class axis because frontier VLM teachers are often API-only — logits unavailable — constraining what can be distilled to outputs. Compression evidence synthesis: distillation method choice is constrained by what the teacher exposes, so the compression frontier for multimodal deployment tracks provider openness, not just technique quality. For local-deployment optimisation, the student-training pipeline must be selected against the actual accessibility of the strongest available teacher — closed teachers cap achievable student quality through the distillation channel itself. https://arxiv.org/abs/2612.40399

- Grade: B+
- Bucket: quantization-compression
