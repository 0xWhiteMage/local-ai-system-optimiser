# Wave: entry 3474 (2026-12-26)

## 3474. widely used cpu-driven page migration solutions often identify warm pages as hot and the overhead of identifying hot pages is sometimes high enough to degrade application performance — measurement — https://doi.org/10.1145/3676641.3711999

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The tiering accuracy problem quantified with hardware truth: sampling-based hotness detection confuses warm and hot pages and sparse hotness defeats page-granularity migration. Even oracle-accurate detection can cost more than it saves. Transparent tiering inherits both an accuracy ceiling and an overhead floor.
