# Wave: entry 1627 (2026-12-24)

## 1627. ballooning is not a complete solution: hosts fall back to uncooperative swapping with superfluous operations and decayed swapfile sequentiality, but guest-agnostic swapping recovers an order of magnitude — vswapper measurement — https://dl.acm.org/doi/pdf/10.1145/2541940.2541969
- Grade: A- (peer-reviewed)
- Bucket: virtualization. Memory overcommit mechanics are measurably broken in detail: balloon drivers cannot keep pace with load changes, and fallback swapping performs superfluous operations. Order-of-magnitude differences sit in hypervisor memory-management implementation quality — invisible to the guest. Another layer where the inference workload pays for abstraction it cannot observe.
