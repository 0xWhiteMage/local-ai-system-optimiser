# Wave: entry 3454 (2026-12-26)

## 3454. analytical kernel launch overhead is 1.3 percent of prefill but 28.5-29.9 percent of decode on llama-3-8b: the launch tax is a decode-phase phenomenon 23 times larger in share — measurement — https://arxiv.org/abs/2609.12923

- Grade: A- (peer-reviewed measurement)
- Bucket: decode-physics. The launch-tax asymmetry quantified on hopper: decode spends nearly a third of its budget on cpu-side dispatch while prefill spends nearly nothing — the phases differ in software overhead as much as hardware demand. Explains why cuda graphs matter little for prefill but transform decode. Decode optimization is partly a host-cpu problem.
