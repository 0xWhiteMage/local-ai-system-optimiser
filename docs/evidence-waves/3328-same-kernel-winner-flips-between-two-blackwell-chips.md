# Wave: entry 3328 (2026-12-26)

## 3328. cutile attention is 2.5x faster than flashattention-2 on b200 but slower on rtx pro 6000 despite both being blackwell: kernel superiority is chip-specific within one architecture family — measurement — https://arxiv.org/abs/2604.23466

- Grade: A- (peer-reviewed measurement)
- Bucket: gpu-compute. The architecture-family fallacy documented: sm_100 and sm_120 share the blackwell name but have different hardware unit scaling — a kernel exploiting tensor memory wins on one and loses on the other. Validates hardware-version-shaped evidence at the finest grain yet: even same-generation same-vendor same-architecture gpus need per-chip kernel selection.
