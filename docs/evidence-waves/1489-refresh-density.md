# Wave: entry 1489 (2026-12-24)

## 1489. dram refresh costs grow with density: 8gb to 32gb devices degrade performance 5.4 to 17.2 percent and double again past 85c — refresh overhead analysis — https://jbk5155.github.io/publications/ASPLOS_2017.pdf
- Grade: A (peer-reviewed architecture analysis)
- Bucket: memory-hardware. Refresh is a growing tax: retention time halves above 85C (doubling refresh frequency) while refresh cycle time grows with density — performance degradation scales from 5.4% at 8Gb to 17.2% at 32Gb densities. Memory-heavy inference on high-density DIMMs pays refresh overhead invisible in bandwidth specifications, and hot memory pays double. Ambient temperature affects memory throughput directly, not just through throttling.
