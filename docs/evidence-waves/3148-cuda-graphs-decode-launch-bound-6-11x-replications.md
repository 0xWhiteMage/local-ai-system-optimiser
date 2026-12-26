# Wave: entry 3148 (2026-12-26)

## 3148. cuda graphs accelerate decode 6.59x in speech recognition and contribute to 11x vlm gains: batch-1 decode is kernel-launch-bound across domains — measurements — https://arxiv.org/abs/2406.03791

- Grade: A- (peer-reviewed measurement)
- Bucket: gpu-compute. The launch-bound decode finding replicated in a second modality: removing per-kernel launch overhead multiplies decode speed wherever kernel count per token is high — the fix is engine-owned graph capture, impossible at os level. Explains the cuda-graph variance across hardware: benefit scales with launch-to-compute ratio, null on bandwidth-saturated hardware.
