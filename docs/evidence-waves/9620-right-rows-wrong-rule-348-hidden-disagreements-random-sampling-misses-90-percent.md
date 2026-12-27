# Wave: entry 9620 (2026-12-26)

## 9620. Test-design analysis with certified recombination: a system can omit a filter condition and still select exactly the right rows — correct outputs do not certify correct logic; boundary-targeted recombination tests expose 348 disagreements among WikiSQL-Transformer predictions that match both the answer and the selected rows, including 80 cases where the filter accepts every qualifying row plus extras, and random sampling with the same test budget would miss nearly nine in ten of those errors. Output-equivalence testing is blind to specification violations wherever the data distribution does not exercise the omitted condition, and error exposure depends on test design, not test volume. https://arxiv.org/abs/2612.41206

- Grade: A
- Bucket: correctness-validation
