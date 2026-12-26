# Wave: entry 3343 (2026-12-26)

## 3343. hopper gmma executes in fixed 64-row matrix fragments: small-batch decode fills only a fraction of each fragment with real token rows making sm utilization misleading — analysis — https://arxiv.org/abs/2609.12923

- Grade: A- (peer-reviewed analysis)
- Bucket: gpu-compute. The utilization-collapse mechanism documented: sm throughput is a time-utilization proxy not a work-efficiency measure — decode can report high utilization while the hardware mostly processes padding. Explains why decode utilization numbers look healthy while achieving a fraction of peak: the counter measures occupancy not useful output.
