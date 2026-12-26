# Wave: entry 4816 (2026-12-26)

## 4816. production completion lengths are median 50 tokens p90 only 163 while prompts run median 3569 making output generation a small fraction of serving work — production measurement — https://arxiv.org/html/2607.02043

- Grade: A (production trace measurement)
- Bucket: serving. The output brevity measured: most production responses are short making decode-heavy optimizations irrelevant for the median workload — median 50 tokens. output-light. prefill-heavy.
