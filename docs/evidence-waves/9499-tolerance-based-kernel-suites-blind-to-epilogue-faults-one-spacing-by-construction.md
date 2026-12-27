# Wave: entry 9499 (2026-12-26)

## 9499. Quantized-kernel conformance measurement over 8,232 layer-fault-regime cells: every one of five epilogue fault classes — scale precision, double rounding, multiplication order, output truncation, fused ordering — moves the output by at most exactly one bfloat16 spacing, so a tolerance of one spacing is blind to the entire class by construction and four of five faults are detected by no check in the suite; only accumulator-exactness violations and operand-sharing breaks are reliably caught. Tolerance-based kernel conformance establishes far less than interchangeability — correctness validation requires bit-exact comparison, not tolerance. https://arxiv.org/abs/2609.00363

- Grade: A
- Bucket: measurement-validity
