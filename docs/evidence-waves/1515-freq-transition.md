# Wave: entry 1515 (2026-12-24)

## 1515. amd frequency transitions take 390-1390 microseconds with a fixed 1ms internal update slot: transition latency is hardware-quantized not instant — zen2 measurement — https://arxiv.org/abs/2108.00808
- Grade: A (controlled measurement, 100k samples per combination)
- Bucket: frequency-scaling. Frequency-change latency is a hardware constant: AMD Zen 2 transitions distribute uniformly across 390-1390us revealing a 1ms internal update interval plus 390us execution. Governor reaction time is bounded below by hardware transition slots — burst workloads shorter than ~1ms can't be frequency-tracked at all, no matter the governor.
