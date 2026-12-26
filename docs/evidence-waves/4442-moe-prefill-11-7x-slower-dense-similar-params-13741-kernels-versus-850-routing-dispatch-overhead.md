# Wave: entry 4442 (2026-12-26)

## 4442. moe prefill is 11.7x slower than dense despite similar activated parameter count because routing dispatches 13741 kernels versus 850 for dense models — measurement — https://arxiv.org/html/2603.12465

- Grade: B+ (controlled measurement)
- Bucket: serving. The moe dispatch overhead documented: expert routing multiplies kernel count by 16x making moe prefill latency host-dispatch-dominated not compute-dominated — moe dispatches heavily. Kernels multiply. Routing costs.
