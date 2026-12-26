# Wave: entry 5983 (2026-12-26)

## 5983. documented root cause finds metal buffer allocation blocking indefinitely rather than erroring when exceeding the recommended max working set size at 75 percent of ram making long context inference hang silently without wired limit management — documented root cause — https://github.com/TheTom/turboquant_plus/blob/main/docs/papers/m5-max-stress-test.md

- Grade: B+ (documented root cause)
- Bucket: mac-evidence. Macgpu critical mechanism: metal hangs not errors at the wired limit making wired awareness a correctness requirement and explaining frozen inference reports — macgpu evidence hardened to correctness grade.
