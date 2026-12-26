# Wave: entry 3871 (2026-12-26)

## 3871. constrained decoding costs 36 microseconds per token in the fastest engine versus 42 milliseconds in the slowest for identical semantics: a 1000x implementation-dependent spread — measurement — https://proceedings.mlsys.org/paper_files/paper/2025/file/5c20ca4b0b20b0bd2f1d839dc605e70f-Paper-Conference.pdf

- Grade: A (mlsys measurement)
- Bucket: serving. The structured-output cost inversion: engine choice determines whether constraints are free or dominant — the same grammar enforcement spans three orders of magnitude across implementations. Feature costs are implementation-dependent not intrinsic. Engine benchmarks must measure the feature being used not assume uniform costs.
