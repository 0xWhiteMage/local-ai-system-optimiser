# Wave: entry 4937 (2026-12-26)

## 4937. promoting only the framework-specific enginecore thread to sched_fifo protects llm serving from cpu interference while leaving other threads under cfs making targeted rt scheduling a measured protection — measurement — https://arxiv.org/abs/2609.05425

- Grade: A- (controlled measurement, multiple engines/models)
- Bucket: serving-evidence. The surgical protection: rt priority for only the engine core thread mitigates host interference without system-wide rt risk — targeted. measured. os-level positive.
