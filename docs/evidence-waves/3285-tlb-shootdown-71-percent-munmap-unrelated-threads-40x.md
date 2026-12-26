# Wave: entry 3285 (2026-12-26)

## 3285. tlb shootdowns consume up to 71.6 percent of munmap time and unrelated spinning threads suffer up to 40x slowdowns on 8-socket machines: coherence costs broadcast to bystanders — measurement — https://nllqi2fkfy-prod.usenix.org/system/files/atc24-gao-bin-scalable.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The tlb coherence broadcast cost documented: memory management operations tax cores that share nothing with the operation — shootdowns are system-wide interference events. Explains mysterious latency spikes in multi-process inference hosts: another process's memory operations can stall yours. Scales with socket count: larger systems pay more for the same operations.
