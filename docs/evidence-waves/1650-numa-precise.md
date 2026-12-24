# Wave: entry 1650 (2026-12-24)

## 1650. numa remote penalties measured precisely: intel skylake 78ns local versus 142ns remote with bandwidth halving 80 to 30 gb/s; amd epyc 115 versus 255ns — pond production measurement — https://arxiv.org/abs/2203.00241
- Grade: A (peer-reviewed production measurement)
- Bucket: numa. The cross-socket tax in precise numbers: latency roughly doubles (78→142ns Intel, 115→255ns AMD) while bandwidth collapses more than half (80→30 GB/s Intel). Remote NUMA access is worse on bandwidth than latency — memory-bound inference suffers disproportionately. Quantifies why the interleaving measurements in entry 1596 reach only half of local bandwidth.
