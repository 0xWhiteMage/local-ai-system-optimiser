# Wave: entry 2772 (2026-12-26)

## 2772. io_uring loses to threaded pread on cached reads but wins 15x on direct random reads: buffered workloads are memcpy-bound not io-bound — the benchmark-memory-bandwidth-not-disk trap — controlled measurement — https://github.com/nazq/io-uring-bench

- Grade: B+ (controlled measurement with methodology confession)
- Bucket: storage-io. The io_uring answer inverts with cache state: warm page-cache reads are memory-bandwidth copies where parallelism across cores wins, direct io is queue-depth-bound where io_uring's design wins 15x. The author confesses wasting a weekend because warm-cache microbenchmarks measure memcpy not disk — the general lesson: storage benchmarks must state which layer they measure, and most measure the wrong one for their conclusion.
