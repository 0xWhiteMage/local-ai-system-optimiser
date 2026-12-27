# Wave: entry 9460 (2026-12-26)

## 9460. Telemetry field report on B300: GPU utilization reads 100% during an NCCL deadlock — board utilization percentage cannot distinguish compute from a communication hang, so utilization-based health monitoring is blind to the failure mode that matters most in distributed runs; power draw by contrast distinguishes compute, communication, data starvation, checkpoint/deadlock, and idle states. https://arxiv.org/abs/2608.05944

- Grade: A-
- Bucket: measurement-validity
