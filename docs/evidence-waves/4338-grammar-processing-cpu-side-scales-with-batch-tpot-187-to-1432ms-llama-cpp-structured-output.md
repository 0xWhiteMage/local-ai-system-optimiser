# Wave: entry 4338 (2026-12-26)

## 4338. constrained decoding cost scales catastrophically with batch on cpu-side grammar engines — llama.cpp tpot degrades 187 to 1432ms from batch 1 to 32 while optimized engines stay flat: structured output is a host-cpu bottleneck — measurement — https://proceedings.mlsys.org/paper_files/paper/2025/file/5c20ca4b0b20b0bd2f1d839dc605e70f-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement, MLSys)
- Bucket: serving. The grammar bottleneck documented: structured output cost is cpu-bound and batch-scaling making grammar engine quality a serving-capacity factor — cpu grammars choke. Batch amplifies. Engine quality determines.
