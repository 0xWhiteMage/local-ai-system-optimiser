# Wave: entry 5421 (2026-12-26)

## 5421. vllm level 1 sleep retains 16.7 gigabytes with cuda graphs holding 6.9 contexts 3.8 and nccl 1.2 making full memory recovery require the complete multi step sleep sequence — vendor documentation measurement — https://vllm.ai/blog-assets/interactive_pages/sleep-whole-gpu-memory-steps.html

- Grade: A- (vendor documentation measurement)
- Bucket: serving-evidence. The sleep anatomy exact: gpu memory release is incremental across subsystem teardown making partial sleep states memory costly — documented. validates the residency power findings.
