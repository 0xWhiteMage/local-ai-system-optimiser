# Wave: entry 5228 (2026-12-26)

## 5228. flashattention uses less than 1 percent of gpu streaming multiprocessors at batch size 1 decode because it parallelizes only across batch and query dimensions — vendor documentation — https://pytorch.org/blog/flash-decoding/

- Grade: A- (vendor documentation, mechanism)
- Bucket: serving-evidence. The decode occupancy floor: standard attention kernels cannot fill the gpu at batch 1 making parallelism structure the decode limiter — mechanism validated.
