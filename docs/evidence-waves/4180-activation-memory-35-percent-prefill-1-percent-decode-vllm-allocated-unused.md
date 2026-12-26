# Wave: entry 4180 (2026-12-26)

## 4180. vllm activation memory is only 35 percent utilized during prefill dropping to 1 percent during decode: engine memory allocation is massively oversized relative to actual usage — measurement — https://arxiv.org/pdf/2506.15155

- Grade: A- (controlled measurement)
- Bucket: serving. The activation memory waste quantified: engines allocate for worst-case context but actual usage is a fraction making memory capacity calculations systematically overprovisioned — activation memory is mostly idle. Allocation is not usage. Engines hoard memory.
