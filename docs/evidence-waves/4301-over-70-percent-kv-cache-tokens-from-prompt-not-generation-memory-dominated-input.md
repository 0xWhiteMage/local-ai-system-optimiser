# Wave: entry 4301 (2026-12-26)

## 4301. over 70 percent of tokens stored in kv caches are from the prompt not generation: memory consumption is input-dominated not output-dominated making prompt length the memory driver — measurement — https://arxiv.org/html/2410.17840v2

- Grade: A- (production measurement)
- Bucket: serving. The memory composition quantified: prompt tokens dominate kv cache making memory consumption input-driven not output-driven — memory is prompt-driven. Input dominates. Generation is minor.
