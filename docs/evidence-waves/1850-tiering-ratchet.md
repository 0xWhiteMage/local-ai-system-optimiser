# Wave: entry 1850 (2026-12-25)

## 1850. linux tiered-memory demotion is non-deterministic but balanced: destination pages vary substantially between runs yet split 1:1 across devices; promotion rates measured at only 0.14-0.60 percent of migrations — cxl platform observation — https://dms.cs.ucy.ac.cy/op/op.Download.php?documentid=18636&version=2
- Grade: B+ (systematic observation, vm caveats noted)
- Bucket: memory-management. Kernel tiering behavior is not energy-proportional and barely promotes at all: demotion dominates migration traffic 1000:1, so tiered memory in practice is a one-way ratchet toward the slow tier. TPP-class research shows linux is 18% off ideal placement even when it works. Tiering as implemented today demotes eagerly and promotes reluctantly — exactly backwards for latency-sensitive inference memory.
