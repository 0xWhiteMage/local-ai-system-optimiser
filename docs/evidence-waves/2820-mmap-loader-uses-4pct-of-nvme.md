# Wave: entry 2820 (2026-12-26)

## 2820. default llama.cpp mmap model loading uses only 4.2 percent of nvme device utilization: 103.5 kib average request size against a 6 gb/s device — instrumentation-chain measurement — https://github.com/LeoRodrigues05/LLM-Frag/blob/master/docs/PROJECT_REPORT.md

- Grade: B+ (instrumented measurement)
- Bucket: storage-io. The utilization-gap quantified with full instrumentation: default loading leaves 95 percent of the storage device idle — model load times are a software artifact, not a hardware limit. The fault-driven demand-loading path cannot generate enough io depth to use modern nvme. Loading is an io-scheduling problem that the default path does not even attempt to solve.
