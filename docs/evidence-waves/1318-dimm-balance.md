# Wave: entry 1318 (2026-12-24)

## 1318. epyc memory configuration balance rules: interleaving requires symmetric channel population; imbalance silently degrades bandwidth — lenovo validated configuration guide — https://lenovopress.lenovo.com/lp2283-balanced-memory-configurations-with-5th-generation-amd-epyc-processors
- Grade: A- (vendor-validated configuration documentation with measurements)
- Bucket: memory-hardware. Memory bandwidth is a population-topology property: balanced channel population (symmetric DIMMs, matching NUMA domains) is required for full interleaving — imbalanced configurations silently degrade bandwidth below spec. The first-order memory-performance variable is physical DIMM topology, validated by vendor STREAM measurements — corroborating the dmidecode below-rated detection's premise.
