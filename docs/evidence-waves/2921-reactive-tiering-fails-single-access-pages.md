# Wave: entry 2921 (2026-12-26)

## 2921. autonuma tiering gains are modest on graph analytics because most pages receive only one memory access over application execution: reactive page-level migration cannot help what is never revisited — measurement — https://iiswc.org/iiswc2022/IISWC2022_42.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The fundamental limit of reactive tiering identified: migration decisions pay off only when pages are accessed repeatedly after migration — single-access workloads make every migration pure cost. Model loading is exactly this access pattern: pages touched once during inference initialization. Explains why autonuma and tiering mechanisms fail for inference workloads specifically — the revisit premise fails.
