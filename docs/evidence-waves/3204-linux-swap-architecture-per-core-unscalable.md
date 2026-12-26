# Wave: entry 3204 (2026-12-26)

## 3204. the linux swap system does not scale with cores: per-core swap resources yield up to 3.4x throughput and 11.5x lower latency on a 128-core machine — kernel measurement — https://www.usenix.org/system/files/fast26-ahn.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The swap scalability ceiling documented: swap metadata and lru locking serialize across cores — swap performance is architecturally bounded independent of storage speed. Explains why swap-heavy inference hosts degrade regardless of nvme quality: the kernel path is the constraint. Validates the read-only swap posture: swap is a degradation mechanism, not a capacity mechanism, at scale.
