# Wave: entry 2410 (2026-12-25)

## 2410. pipeline parallelism increases end to end latency on all tested systems: more gpus does not reduce time to solution for inference — measurement — https://sc25.supercomputing.org/proceedings/posters/poster_files/post253s2-file2.pdf
- Grade: A- (measurement)
- Bucket: serving-config. The scale-out negative result replicated on hpc infrastructure: parallelism adds latency for single-batch inference. Scaling helps throughput-serving, hurts latency-serving — the two goals need opposite topologies. User-facing guidance input: more gpus is not faster inference for a single user, corroborating the capacity-cliff and tp-overhead evidence.
