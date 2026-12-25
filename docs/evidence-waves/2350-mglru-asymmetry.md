# Wave: entry 2350 (2026-12-25)

## 2350. mglru placement asymmetry inverts inference preference: file pages land in old generations and evict first while anonymous concentrate in youngest — opposite of what mmap model loading needs — mechanism analysis — https://doi.org/10.1145/3828523.3857058
- Grade: A (production-scale mechanism analysis)
- Bucket: memory-management. The mglru-inference mismatch mechanized: faulted-in pages (anonymous) enter young while readahead file pages enter old — model files accessed via mmap readahead become eviction candidates first. The kernel's generational placement structurally deprioritizes exactly the pages inference most needs resident. Explains and deepens the mglru production regression evidence: it's not a tuning failure, it's a placement-architecture mismatch.
