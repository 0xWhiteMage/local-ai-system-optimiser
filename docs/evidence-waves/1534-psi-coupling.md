# Wave: entry 1534 (2026-12-24)

## 1534. psi pressure captures application sensitivity that raw promotion metrics miss: slower swap backends directly raise memory pressure through longer fault resolution — tmo analysis — http://www.cs.cmu.edu/~dskarlat/publications/tmo_asplos22.pdf
- Grade: A (peer-reviewed, production-deployed at Meta)
- Bucket: memory-pressure. Why PSI is the right signal: it naturally factors in application sensitivity to memory-access slowdown AND backend speed — slower swap devices directly increase measured memory pressure because faults resolve slower. Low-level metrics (promotion rate, swap size) can't capture this coupling. Memory-offload effectiveness is a pressure outcome not a movement count: corroborates the watchdog's pressure-based design from the production-deployment direction.
