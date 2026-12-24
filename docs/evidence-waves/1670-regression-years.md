# Wave: entry 1670 (2026-12-24)

## 1670. kernel performance regressions can live for years undetected: one measured regression persisted over three years with large effect, and identical repeated experiments showed large variability — upgrade troubles analysis — https://doi.org/10.1145/2506164.2506175
- Grade: B+ (peer-reviewed experience study)
- Bucket: kernel-evolution. Long-lived regressions are the norm, not the exception: the kernel's pace means performance effects can persist for years because nobody measures the right workload. Validates both directions of the evidence pipeline: upgrading helps sometimes, hurts sometimes — measurement on the specific workload is the only arbiter, and published kernel-version results expire quickly.
