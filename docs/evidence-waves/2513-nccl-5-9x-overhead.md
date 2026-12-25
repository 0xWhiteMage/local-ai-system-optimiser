# Wave: entry 2513 (2026-12-25)

## 2513. nccl all reduce is 5-9x slower than one shot host relay at decode sizes on spark clusters: 90us versus 17us at 10kib — small collective overhead is implementation artifact — measurement — https://github.com/christopherowen/dgx-spark-networking
- Grade: A- (controlled measurement with open reproduction)
- Bucket: gb10-cluster. The nccl small-message penalty quantified with a working alternative: decode-size collectives cost microseconds of pure overhead in stock nccl — the tp decode penalty is substantially software, not interconnect. Strong validation of the nccl-artifact evidence: cluster decode performance is partly waiting for better collective implementations. Engine/library-level, not user-tunable, but changes cluster value calculations.
