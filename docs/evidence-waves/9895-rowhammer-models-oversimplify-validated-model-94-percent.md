# Wave: entry 9895 (2026-12-26)

## 9895. DRAM read-disturbance error-model validation across 24 commercial DDR4 modules from five manufacturers plus one HBM2 stack: existing architecture-level error models oversimplify the sophisticated conditions of read-disturbance bitflips — access patterns, timings, and data patterns all matter — while a device-mechanism-principled model fitted on 72 HC_first measurements per module validates at 94.4% accuracy against 178 new measurements covering new victim rows, access patterns, and timings beyond the fitted range. Bitflip susceptibility is mechanism-dependent at the cell level: three distinct victim cell types respond differently to neighboring and passing wordline behavior, so single-mechanism models mispredict exactly the adversarial access patterns that matter. Rowhammer vulnerability assessment with simplified models is unreliable in both directions — both false safety and false alarm. Security-relevant hardware validation requires device-level mechanism fidelity, validated out-of-sample. https://arxiv.org/abs/2611.36579

- Grade: A
- Bucket: security-privacy
