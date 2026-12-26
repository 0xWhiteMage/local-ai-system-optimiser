# Wave: entry 2956 (2026-12-26)

## 2956. decode communication time rises 4.7x when scaling from 4 to 8 gpus across nodes while tensor and hybrid parallel both show poor strong scaling — production-cluster measurement — https://sc25.supercomputing.org/proceedings/posters/poster_files/post253s2-file3.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: networking. The multi-node scaling reality quantified: communication cost grows superlinearly when crossing node boundaries, making time-to-solution scale far worse than gpu count. Replicates the tp-node-boundary evidence at production scale: decode parallelism is interconnect-limited, and adding nodes can approach zero marginal benefit. Cluster sizing is a communication-arithmetic decision, not a capacity decision.
