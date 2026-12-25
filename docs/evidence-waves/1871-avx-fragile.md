# Wave: entry 1871 (2026-12-25)

## 1871. vectorized code degrades more under co-location: avx inference throughput fell 49 percent at 3 instances while non-vectorized fell 1 percent — dram stall time not bandwidth exhaustion is the mechanism — isa contention measurement — https://doi.org/10.5753/eradse.2026.32781
- Grade: A- (controlled measurement with counter analysis)
- Bucket: interference. Counterintuitive and important: optimized code is MORE fragile under interference — avx paths generate 4x the llc-load events per token, so contention hits them hardest. Bandwidth never approached peak: the degradation is stall time at shared cache/memory control structures, invisible to bandwidth monitoring. Deploying optimized cpu inference co-located can perform worse than naive code — the optimization advantage is an uncontended-machine property.
