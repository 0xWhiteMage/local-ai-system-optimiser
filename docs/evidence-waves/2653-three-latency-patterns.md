# Wave: entry 2653 (2026-12-25)

## 2653. production inference requests fall into three distinct latency patterns: latency sensitive streaming, deadline sensitive batch, compound agent chains — user study corroborated analysis of millions of requests — nsdi — https://nllqi2fkfy-prod.usenix.org/system/files/nsdi26-zhang-wei.pdf
- Grade: A (peer-reviewed production analysis)
- Bucket: inference-architecture. Serving requirements are type diverse: the right latency metric differs per request class — ttft for interactive, end to end for deadline, chain completion for agents. Single slo serving is wrong for mixed workloads. Agent workloads compound latency requirements across dependent calls — decode speed matters multiplied through chains.
