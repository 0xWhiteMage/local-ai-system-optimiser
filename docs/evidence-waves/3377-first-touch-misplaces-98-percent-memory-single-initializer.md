# Wave: entry 3377 (2026-12-26)

## 3377. four of seven applications allocate at least 98 percent of memory on a single node because one thread initializes data all threads use: first-touch cannot represent shared access — measurement — https://arxiv.org/abs/2612.28865

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The first-touch structural limitation quantified: initialization patterns determine placement regardless of usage — shared data is always misplaced for most threads. Explains why inference numa placement matters: model loading single-threaded then inference multi-threaded guarantees misplacement. Neither first-touch nor interleave is universally best — placement must follow access not allocation.
