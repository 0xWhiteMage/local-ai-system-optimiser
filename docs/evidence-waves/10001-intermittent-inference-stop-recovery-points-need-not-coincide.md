# Wave: entry 10001 (2026-12-26)

## 10001. SLICE intermittent-inference measurement on FRAM-based MSP430 energy-harvesting hardware: the key observation is that stop and recovery points need not coincide — separating where computation can stop, what must be preserved there, and when the application preserves it yields 5.9-14.3x speedup over a CPU-based TensorFlow Lite Micro port and 1.16-4.58x over the checkpoint-enabled Lupe baseline, while supporting models with up to 2.4x as many weights as evaluated intermittent frameworks. Frameworks coupling persistence with computation multiply nonvolatile-memory traffic, energy overhead, and memory wear — the cost is structural, not implementational. Power-failure resilience is a scheduling-placement problem: what must survive a power failure is far smaller than what exists at any instant, and checkpointing everything is the default-only because the separation was not made explicit. Battery-free and energy-harvesting inference is viable at meaningful model scale when persistence granularity is a design choice rather than a framework invariant. https://arxiv.org/abs/2612.37948

- Grade: A-
- Bucket: power-governance
