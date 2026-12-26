# Wave: entry 4727 (2026-12-26)

## 4727. in expert-offloaded moe inference the gpu wait-for-cpu time reaches 196-216 percent of gpu expert execution time meaning the cpu path is slower than the entire gpu compute making offload host-bound — measurement — https://cse.hkust.edu.hk/~weiwa/papers/chorus-atc26.pdf

- Grade: B+ (controlled measurement)
- Bucket: serving. The offload inversion: cpu-side expert management takes twice as long as the gpu work itself making moe offload decisively host-limited not capacity-limited — 2x slower than compute. host-bound. offload economics broken.
