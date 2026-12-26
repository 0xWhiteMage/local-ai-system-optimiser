# Wave: entry 2957 (2026-12-26)

## 2957. adaptive interrupt coalescing heuristics produce disastrous results because devices lack semantic information about which requests are latency-sensitive — calibrated interrupts gain 35 percent throughput and 37 percent lower latency — osdi measurement — https://www.usenix.org/system/files/osdi21-tai.pdf

- Grade: A (peer-reviewed)
- Bucket: storage. The semantic-gap failure in hardware heuristics: devices guessing at latency sensitivity get it wrong because the information lives in software — no heuristic can bridge the gap. Hardware adaptive behaviors are systematically wrong for mixed workloads; the fix is explicit semantics, not better heuristics. Replicates at device level the governor-incompetence evidence from cpus.
