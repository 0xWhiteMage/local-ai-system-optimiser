# Wave: entry 2702 (2026-12-26)

## 2702. rtx 3090 4090 5090 joules per token estimated from cited measurements: decode rarely pulls full rated power, bands at 38-79 percent of rating — 0.76-1.9 joules per token across generations — compilation with explicit estimation — https://tokenbenchlog.com/rtx-3090-vs-4090-vs-5090-for-llm/

- Grade: C (compilation, honestly labelled estimation)
- Bucket: measurement-methodology. Useful for what it confesses: generation-to-generation efficiency comparisons are mostly arithmetic on rated power because measured decode draw is rarely published — decode pulls 38-79 percent of rating so per-token energy estimates span 2x bands. The honest labelling is the lesson: any efficiency-per-watt comparison of GPUs that does not measure power during the decode phase itself is arithmetic, not measurement.
