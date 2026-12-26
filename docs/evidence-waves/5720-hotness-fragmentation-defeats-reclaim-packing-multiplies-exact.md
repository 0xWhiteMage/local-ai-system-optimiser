# Wave: entry 5720 (2026-12-26)

## 5720. hotness fragmentation defeats linux proactive reclaim — packed object layout saves 40 to 50 percent memory through zswap versus 0 to 27 percent for scattered layout because a few hot objects per page pin whole pages making object placement not just compressibility the reclaimability determinant — controlled measurement — https://arxiv.org/html/2612.02176

- Grade: A- (controlled measurement, paired design)
- Bucket: memory-evidence. The fragmentation reclaim wall: scattered hotness pins pages making compressed memory useless exactly when fragmentation is worst — measured.
