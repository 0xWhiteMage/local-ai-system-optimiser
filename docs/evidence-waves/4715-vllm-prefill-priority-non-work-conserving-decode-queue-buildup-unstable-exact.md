# Wave: entry 4715 (2026-12-26)

## 4715. vanilla prefill-prioritized scheduling is proven non-work-conserving with short prefill requests causing decode queue buildup and instability while decode-prioritized designs block prefill making scheduler class a stability determinant — measurement — https://arxiv.org/html/2504.07347v1

- Grade: B+ (controlled measurement, analytical)
- Bucket: serving. The scheduler stability classes: prefill-first is unstable under short-prompt load and decode-first starves prefill making only hybrid work-conserving schedulers stable — both pure policies unstable. hybrid required. engine-owned.
