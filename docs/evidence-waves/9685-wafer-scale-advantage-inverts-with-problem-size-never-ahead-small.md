# Wave: entry 9685 (2026-12-26)

## 9685. Controlled cross-vendor comparison of the same numerical target — FP32 CG inside FP64 iterative refinement to a true 1e-10 residual — across wafer-scale, A100, H200, and MI300A: on matrices with 29-78 million nonzeros the wafer solves 1.2-2.9 times faster, but on 4-5-million-nonzero matrices it is SLOWER than the H200 and MI300A at 0.51-0.80x, and counting setup amortization it is never ahead on the small ones. Hardware superiority is problem-size-dependent, not absolute; matrix size determines the winner, and breakeven requires 5-551 repeated solves even where the wafer wins. https://arxiv.org/abs/2612.37149

- Grade: A
- Bucket: measurement-validity
