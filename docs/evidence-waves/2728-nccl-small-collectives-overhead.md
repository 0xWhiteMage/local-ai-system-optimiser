# Wave: entry 2728 (2026-12-26)

## 2728. gpu collectives optimized for bandwidth not latency: nccl ring baseline 10-12us nearly constant at decode message sizes, speed-of-light floor near 1us — custom kernels within 7 percent of sol — sc measurement — https://spcl.ethz.ch/Publications/.pdf/shen-low-latency-nccl.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: networking. The decode-communication overhead quantified against physics: stock nccl collectives cost 10-12us regardless of how small the message — the entire cost is synchronization machinery, not data movement. Decode-sized collectives are 90 percent pure overhead relative to the speed-of-light bound. Tensor-parallel decode pays microseconds per layer per token for coordination that physics prices at nanoseconds — the communication share of decode latency is implementation artifact, not interconnect limit.
