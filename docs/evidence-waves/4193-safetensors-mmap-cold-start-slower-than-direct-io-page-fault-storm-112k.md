# Wave: entry 4193 (2026-12-26)

## 4193. safetensors mmap loading is 4.7x slower than optimized direct io on cold start due to 112 thousand page faults: mmap loading is page-fault-bound not bandwidth-bound — measurement — https://arxiv.org/pdf/2401.14351v2

- Grade: A- (controlled measurement)
- Bucket: serving. The mmap cold start penalty quantified: page fault overhead dominates mmap loading making direct io superior for cold start despite mmap theoretical advantages — mmap loading is fault-bound. Page faults are the cost. Direct io wins cold.
