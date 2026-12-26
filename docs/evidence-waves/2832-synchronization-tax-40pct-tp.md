# Wave: entry 2832 (2026-12-26)

## 2832. the synchronization tax consumes nearly 40 percent of tensor-parallel communication time: gpus arrive at collectives hundreds to thousands of microseconds apart despite identical kernels, 78 percent attributed to gemm runtime variation, grows logarithmically with domain size — 300k collectives measured — https://arxiv.org/abs/2608.22503

- Grade: A (large-scale measurement)
- Bucket: networking. The collective-waiting decomposition: tensor-parallel communication time is mostly waiting for the slowest rank, not transferring bytes — so fabric bandwidth improvements miss the dominant term. The tax grows with domain size logarithmically, meaning scale-up economics worsen with size in a way simulators miss. Hardware variance between identical gpus (the 8-unit bandwidth tier finding) directly feeds this tax.
