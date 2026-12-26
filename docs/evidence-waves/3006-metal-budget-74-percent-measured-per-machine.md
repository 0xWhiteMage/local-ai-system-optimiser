# Wave: entry 3006 (2026-12-26)

## 3006. metal recommended working set measures 74-78 percent of installed memory varying by machine: real budgets must be measured per machine with ioreg not assumed from rules of thumb — measurement documentation — https://modelpiper.com/blog/iogpu-wired-limit-mb-mac

- Grade: B+ (measurement documentation)
- Bucket: apple-silicon. The measurement-over-rule-of-thumb correction: the gpu budget varies by machine generation and os version — 24.96 of 32 gib on one machine, 17.76 of 24 on another — capacity planning with assumed percentages misfits real machines. Validates macgpu reading the actual recommendedMaxWorkingSetSize rather than computing from ram size.
