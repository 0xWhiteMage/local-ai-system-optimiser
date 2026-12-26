# Wave: entry 3988 (2026-12-26)

## 3988. kv cache memory utilization spans 96.3 percent in vllm versus 20.4-38.2 percent in prior systems: memory management quality not hardware determines serving capacity — vendor documentation — https://dl.acm.org/doi/pdf/10.1145/3600006.3613165

- Grade: A+ (sosp peer-reviewed measurement)
- Bucket: serving. The memory-management capacity gap quantified: identical hardware serves 2-8x more load purely through allocation design making memory management the primary serving capacity lever — engine internals dwarf system tuning. Capacity is software-made. Memory efficiency is the serving multiplier.
