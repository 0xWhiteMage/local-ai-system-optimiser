# Wave: entry 3202 (2026-12-26)

## 3202. structured generation mask computation spans 36 to 7069 microseconds per token across engines: the constraint engine can cost more than the model itself — measurement — https://proceedings.mlsys.org/paper_files/paper/2025/file/5c20ca4b0b20b0bd2f1d839dc605e70f-Paper-Conference.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The structured-output engine spread quantified precisely: a 200x range in per-token overhead means engine selection determines whether json mode is free or doubling latency. Xml and python grammars cost up to 427 microseconds even in the best engine. Structured output cost is implementation-determined, validating engine-level rather than workload-level conclusions.
