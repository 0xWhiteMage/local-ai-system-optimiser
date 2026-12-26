# Wave: entry 3505 (2026-12-26)

## 3505. prefill latency is highly sensitive to gpu frequency reduction while decode is barely affected: dvfs has opposite effects on the two inference phases because their bottlenecks differ — measurement — https://www.mdpi.com/2079-9292/15/10/2139

- Grade: B+ (controlled measurement)
- Bucket: clocks. The phase-asymmetric frequency sensitivity quantified: compute-bound prefill scales with clock while memory-bound decode does not — a single frequency policy cannot serve both. Energy savings from frequency reduction are free in decode but cost ttft in prefill. Validates clock-ceiling benefits for decode-dominant workloads specifically.
