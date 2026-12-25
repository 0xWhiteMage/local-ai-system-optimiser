# Wave: entry 2167 (2026-12-25)

## 2167. swappiness arithmetic source-verified: anon priority equals swappiness, file priority equals 200 minus swappiness, then weighted by measured refault io costs — the default 60 means 60 versus 140 not a percentage — kernel source analysis — https://maxdoubin.com/blog/swappiness-is-not-a-percentage
- Grade: A- (kernel-source-verified analysis)
- Bucket: memory-management. The semantics definitively documented with the actual code: swappiness is a weight numerator against a 200 total, modulated by measured refault costs — the kernel already knows which list is expensive and swappiness is a thumb on that scale. At swappiness 10 the scan split is 19-to-1 against anon — a preference not a prohibition, which is why hosts with low swappiness still swap under sustained pressure. The universal low-swappiness advice misreads the mechanism entirely.
