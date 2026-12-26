# Wave: entry 2730 (2026-12-26)

## 2730. nccl uses streaming multiprocessors for data movement slowing overlapped computation — cost grows with interconnect bandwidth — zero-sm design systematic guide — measurement — https://arxiv.org/abs/2611.18075

- Grade: A- (peer-reviewed measurement)
- Bucket: networking. The hidden compute tax of communication: nccl spends the gpu's own compute units moving data, so communication and computation contend for the same resource — faster interconnects make the contention worse, not better. Cluster decode scaling hits a ceiling that is compute starvation from the communication layer itself, invisible in bandwidth measurements.
