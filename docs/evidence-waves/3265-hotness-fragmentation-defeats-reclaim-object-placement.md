# Wave: entry 3265 (2026-12-26)

## 3265. object placement determines reclaim outcome: scattered layouts at 5-20 percent hot fractions make every page look active to the kernel though only a fraction of bytes are touched — measurement — https://arxiv.org/abs/2612.02176

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The reclaim-effectiveness structural limit documented: hotness fragmentation means the kernel cannot reclaim memory that is mostly cold — reclaim efficiency is an application memory-layout property, not a kernel policy. Explains why memory reclamation helps some workloads and churns others: layout determines whether cold bytes are reclaimable. Memory compaction of objects is the missing primitive.
