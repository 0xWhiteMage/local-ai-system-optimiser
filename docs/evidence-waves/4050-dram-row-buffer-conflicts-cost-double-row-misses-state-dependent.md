# Wave: entry 4050 (2026-12-26)

## 4050. dram access cost is state-dependent: row buffer conflicts cost at least double row misses because precharge must complete first — memory performance depends on access ordering not just volume — measurement — https://www.pdl.cmu.edu/PDL-FTP/associated/19sigmetrics_dramcharacterization.pdf

- Grade: A+ (sigmetrics peer-reviewed measurement)
- Bucket: linux-memory. The dram state machine cost documented: memory access cost is not uniform but depends on what the previous access left open making bandwidth a function of access ordering — memory traffic volume understates the performance story. Memory performance is ordering-dependent. Dram is a stateful resource.
