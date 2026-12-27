# Wave: entry 9543 (2026-12-26)

## 9543. Hardware numerics feature-testing on Intel XMX and AMX units: the undocumented XMX cores accumulate product pairs in two interleaved chains with four extra alignment bits and round-down of aligned terms, while AMX units accumulate even and odd indexed products in two chains of fp32 fused multiply-adds — bit-accurate models confirm matrix-unit numerics differ between vendors and between generations of the same vendor; because the accumulation order and rounding are silicon-fixed and differ across the x86 accelerator line itself, bit-exact cross-vendor inference is impossible without canonical-order software arithmetic, extending the cross-vendor bitwise evidence to Intel hardware. https://arxiv.org/abs/2612.37941

- Grade: A
- Bucket: correctness-validation
