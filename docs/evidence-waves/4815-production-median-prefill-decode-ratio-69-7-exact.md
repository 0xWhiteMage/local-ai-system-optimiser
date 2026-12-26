# Wave: entry 4815 (2026-12-26)

## 4815. production serving traces normalized to deepseek-v2-lite show median prefill-to-decode token ratio of 69.7 with p90 prompts at 10336 tokens versus median completions of only 50 making real serving overwhelmingly input-dominated — production measurement — https://arxiv.org/html/2607.02043

- Grade: A (production trace measurement)
- Bucket: serving. The production ratio exact: real deployments process 70x more prefill than decode tokens by count making prefill capacity and cache hits the dominant economics — 70:1 ratio. input-dominated. production-measured.
