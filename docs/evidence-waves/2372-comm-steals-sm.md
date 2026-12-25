# Wave: entry 2372 (2026-12-25)

## 2372. communication kernels themselves consume streaming multiprocessors: communication steals compute resources not just time — analysis — https://proceedings.mlsys.org/paper_files/paper/2026/file/73ba81c7b25134a559c8a9c39ec1a4c3-Paper-Conference.pdf
- Grade: A (peer-reviewed)
- Bucket: distributed. The hidden cost of tp communication: the network operations consume the same compute units inference needs. Communication overhead is doubly expensive — time plus capacity. Explains sublinear scaling beyond bandwidth arithmetic. Relevant to small-cluster inference: the communication overhead is partly a compute-capacity theft invisible in bandwidth measurements.
