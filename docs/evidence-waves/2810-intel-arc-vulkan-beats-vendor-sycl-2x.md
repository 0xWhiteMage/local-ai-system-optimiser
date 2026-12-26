# Wave: entry 2810 (2026-12-26)

## 2810. intel arc b580 vulkan doubles tokens per second versus intel own sycl backend: community backend beats vendor stack on vendor hardware — issue-tracker measurement — https://github.com/intel/ipex-llm/issues/12991

- Grade: B+ (measurement, multiple reporters)
- Bucket: intel-platform. The vendor-stack inversion: intel's own inference backend loses 2x to the community vulkan path on intel's own silicon — backend maturity does not correlate with vendor ownership. Backend selection must be measured per platform because reputation predicts nothing — the newest backends sometimes win through simplicity.
