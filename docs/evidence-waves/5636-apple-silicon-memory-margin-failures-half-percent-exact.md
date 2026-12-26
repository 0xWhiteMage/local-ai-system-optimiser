# Wave: entry 5636 (2026-12-26)

## 5636. apple silicon inference can oom when planned memory exceeds the wired ceiling by under half a percent with engine accounting passing naive checks but failing the real hardware limit making exact ceiling arithmetic mandatory — production measurement — https://github.cnmirror.space/antirez/ds4/pull/893

- Grade: B+ (production measurement)
- Bucket: macgpu. The margin exactness requirement: model fitting on apple silicon fails at sub percent margins making approximate memory headroom arithmetic insufficient — production measured.
