# Wave: entry 2851 (2026-12-26)

## 2851. dgx spark tuning documentation: without mlock the kernel evicts model pages under pressure and gpu access slows looking like a fall-back-to-cpu stall — mlock silently fails without raising the 8mb rlimit — operator documentation — https://github.com/jschmied/dgx-spark-setup-guide/blob/main/08-performance-tuning.md

- Grade: B+ (operator documentation)
- Bucket: gb10-memory. The unified-memory eviction mechanism documented operationally: page eviction on shared-memory systems degrades gpu access directly — the symptom masquerades as a backend problem. And the protection itself silently fails at default rlimits: mlock without limitmemlock is a no-op with a hidden warning. Configuration verification requires reading the journal, not trusting the flag.
