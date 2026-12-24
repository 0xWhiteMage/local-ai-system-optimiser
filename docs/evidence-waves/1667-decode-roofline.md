# Wave: entry 1667 (2026-12-24)

## 1667. decode memory-boundedness verified at r-squared 0.987: tokens-per-second divided by model size lands on one line across seven models, implying 70 percent of measured memory bandwidth — roofline verification — https://manunicholasjacob.com/writing/decode-is-memory-bound/
- Grade: B+ (independent measurement, replication-grade)
- Bucket: inference-mechanics. The memory-bound decode law verified cleanly: seven models 0.5-7B all land on the bandwidth line with R²=0.987, sustaining 70% of the machine's measured read bandwidth. Same law, different constant on Raspberry Pi — the rule is hardware, not software. CPU decode efficiency at 70% of physical bandwidth leaves little software headroom: corroborates the structural-ceiling findings.
