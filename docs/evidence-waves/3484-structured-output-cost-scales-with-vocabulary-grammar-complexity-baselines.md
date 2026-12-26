# Wave: entry 3484 (2026-12-26)

## 3484. baseline constrained decoding cost scales linearly with vocabulary size and explodes with grammar complexity while optimized engines stay constant: the same semantic constraint costs 36 microseconds or 427 milliseconds per token — measurement — https://proceedings.mlsys.org/paper_files/paper/2025/file/5c20ca4b0b20b0bd2f1d839dc605e70f-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: engines. The structured-output cost structure quantified: per-token mask computation is a cpu-side cost whose magnitude depends on engine implementation not semantics — a 10000x spread for identical json output. Replicates and extends the constrained-decoding findings: the cost is engine-owned and grammar-complexity-dependent. Decode-heavy structured workloads can be cpu-bound on the mask.
