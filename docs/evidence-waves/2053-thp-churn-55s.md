# Wave: entry 2053 (2026-12-25)

## 2053. os-caused jvm pauses reach 55 seconds from thp split-collapse churn under memory pressure: 10gb split in five minutes while khugepaged tops cpu — production investigation — https://doi.org/10.17706/jsw.11.10.1008-1025
- Grade: A- (production root-cause analysis)
- Bucket: memory-hugepages. The churn cycle quantified in production: under pressure the kernel splits hugepages for swapping while simultaneously scanning to re-collapse them — paying both costs in a loop while applications stall for tens of seconds. The interaction between thp and memory pressure is pathological, not merely unhelpful. Strengthens the evidence that thp-always is wrong for memory-pressured workloads, now with the vicious-cycle mechanism.
