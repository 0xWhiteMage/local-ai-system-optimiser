# Wave: entry 3164 (2026-12-26)

## 3164. iteration-level gpu frequency control separating prefill and decode saves 21-25 percent energy with unchanged slo attainment: default governors treat both phases uniformly wasting power in memory-bound decode — measurement — https://www.mdpi.com/2079-9292/15/10/2139

- Grade: A- (peer-reviewed measurement)
- Bucket: energy. The phase-aware frequency finding replicated across three independent systems — ecoinfer greenllm and beam all converge: decode is memory-bound so frequency cuts there are nearly free, while prefill needs clocks. But the control must live inside the serving engine iteration loop — os-level or driver-level static frequency setting cannot implement phase-asymmetric policy. Engine-owned, correctly advisory.
