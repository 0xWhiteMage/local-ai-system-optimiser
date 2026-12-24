# Wave: entry 1530 (2026-12-24)

## 1530. thread primitive costs are kernel-crossing-dominated: context switches cost 0.24-0.71 microseconds varying 3x across implementations mainly by kernel crossing count — threading microbenchmark — http://people.eecs.berkeley.edu/~necula/Papers/capriccio-sosp-2003.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: threading. What threading actually costs: context switches 0.24-0.71us, creation 17-38us, with variance dominated by kernel-crossing counts — user-space scheduling halves the switch cost. Thread-pool sizing for inference preprocessing/postprocessing trades these fixed costs against parallelism: per-token work at microsecond scale makes threading overhead non-negligible.
