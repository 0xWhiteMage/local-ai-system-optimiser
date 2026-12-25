# Wave: entry 2252 (2026-12-25)

## 2252. loading a model into gpu raises idle power 18w before any inference: active idle vs inactive idle — measurement — https://www.cs.ucr.edu/~ajaha004/files/GPU-NEST.pdf
- Grade: A- (controlled measurement)
- Bucket: power. The parked-model tax isolated on t4: 10w empty idle becomes 28w with model loaded — consistent with the h100 parking-tax evidence (99% of which was the cuda context). The idle cost structure is now measured across generations: contexts cost, memory contents mostly don't. Consolidation and context-sharing is the serving energy lever.
