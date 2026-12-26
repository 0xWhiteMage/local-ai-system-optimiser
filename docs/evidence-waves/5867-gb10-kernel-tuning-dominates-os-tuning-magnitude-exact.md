# Wave: entry 5867 (2026-12-26)

## 5867. gb10 kernel level tuning measurement finds 58 percent prefill and 9.5 percent decode gains plus 26.5 percent from cutlass alignment fixes dwarfing os level tuning magnitudes confirming kernel and engine optimization as the highest leverage layer on the platform — controlled benchmark measurement — https://forums.developer.nvidia.com/t/introducing-vllm-tune-kernel-tuning-cli-for-vllm-on-dgx-spark/368039

- Grade: B+ (controlled benchmark measurement)
- Bucket: gb10-evidence. Kernel tuning magnitude dominance: engine kernel fixes worth 26 to 58 percent while os tuning operates in single digits confirming the evidence hierarchy where engine configuration dominates — os tuning scope correctly bounded.
