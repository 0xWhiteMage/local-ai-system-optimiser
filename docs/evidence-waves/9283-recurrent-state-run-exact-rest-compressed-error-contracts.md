# Wave: entry 9283 (2026-12-26)

## 9283. Hybrid-model recurrent state dilemma explained: a running state is rewritten at every token so rounding errors accumulate in proportion to memory length, while a resting state (snapshot or cached prefix) is rounded once and the recurrence provably contracts this error — one precision for two different uses is the mistake; exact running + compressed resting preserves reasoning accuracy while lifting concurrency. https://arxiv.org/abs/2612.07603

- Grade: A
- Bucket: memory-hierarchy
