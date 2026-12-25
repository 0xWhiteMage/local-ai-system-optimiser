# Wave: entry 2659 (2026-12-25)

## 2659. mmap memory cliff quantified: losing 6-9 percent of required memory removes 70-90 percent of decode speed because lru evicts exactly the page needed next in sequential scan — linux reads 1.7-3.3x more per token than missing — measurement — https://github.com/Moayad717/tell-the-kernel
- Grade: A- (controlled measurement with kernel module)
- Bucket: memory-management. The mmap eviction cliff mechanism nailed: decode reads every weight in the same order every token, so lru eviction picks precisely the worst victim — the cliff shape is structural not gradual. The multi generational lru reproduces the behavior in two fixed lists. The memory headroom requirement for mmap inference is sharper than intuition: small shortfalls are catastrophic. Direct support for the doctor memory headroom emphasis.
