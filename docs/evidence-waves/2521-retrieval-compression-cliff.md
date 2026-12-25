# Wave: entry 2521 (2026-12-25)

## 2521. long context retrieval accuracy drops up to 16 percent at 4 bit regardless of quantization method: retrieval is compression sensitive — controlled measurement — https://arxiv.org/html/2505.20276
- Grade: A- (controlled measurement)
- Bucket: inference-architecture. The compression sensitivity is task specific: retrieval degrades at 4 bit across all methods — the failure is intrinsic to precision, not implementation. Fp8 and int8 preserve accuracy — the 4 bit boundary is a quality cliff for retrieval workloads. Quantization selection needs the use case: chat tolerates what retrieval cannot.
