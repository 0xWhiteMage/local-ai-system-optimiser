# Wave: entry 4052 (2026-12-26)

## 4052. whole-model residency constraint costs up to 46x completion time on memory-constrained multi-model serving: partial weight residency is the enabling architecture for tight memory — measurement — https://arxiv.org/abs/2610.19822

- Grade: B+ (controlled measurement)
- Bucket: serving. The residency granularity cost quantified: requiring whole models resident forces catastrophic swapping when several models share constrained memory while partial residency collapses the problem — memory-constrained serving needs sub-model granularity. Model placement granularity is capacity. Whole-model thinking is memory waste.
