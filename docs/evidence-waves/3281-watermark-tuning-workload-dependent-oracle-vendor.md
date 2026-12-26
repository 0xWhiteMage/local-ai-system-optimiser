# Wave: entry 3281 (2026-12-26)

## 3281. oracle vendor documentation: the correct watermark depends on workload memory consumption patterns — steady allocators and bursty allocators need different values and no single setting serves both — vendor documentation — https://blogs.oracle.com/linux/anticipating-your-memory-needs

- Grade: A (vendor documentation)
- Bucket: linux-memory. The vendor confirmation that watermark tuning is workload-shaped: raising watermarks trades memory for fewer stalls, and the correct amount depends on allocation burstiness. The project's watermark target implements a burst-tolerant posture appropriate for inference but is correctly not universal. Vendor documentation of the no-universal principle at the exact knob the project manages.
