# Wave: entry 3172 (2026-12-26)

## 3172. pcie links in llm workloads average only 8-27 percent utilization with usage below 12.5 percent over 60 percent of the time: traffic is periodic and bursty not continuous — measurement — https://dl.acm.org/doi/pdf/10.1145/3789240.3829130

- Grade: A- (peer-reviewed measurement)
- Bucket: hardware. The pcie underutilization quantified: links are idle most of the time because transfers are phase-aligned bursts — average bandwidth provisioning massively overprovisions for the bursty reality. Explains why pcie generation matters less than expected for inference: the constraint is burst latency not sustained bandwidth, and link idle capacity is poolable across accelerators.
