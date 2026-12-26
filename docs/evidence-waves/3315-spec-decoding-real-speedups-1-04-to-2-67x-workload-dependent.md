# Wave: entry 3315 (2026-12-26)

## 3315. self-speculative decode speedups range 1.04-2.67x across techniques and models with layer-skipping modest and early-exit better: technique selection is workload-determined — measurement — https://www.eecg.toronto.edu/~ganesa10/assets/pdfs/selfspecdecode-icml2026.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: speculation. The speculation landscape characterized: no technique dominates — layer skipping gives 1.04-1.48x while early exit reaches 1.49-2.67x with outliers to 5.9x on degenerate loops. Real speedups are far below marketing numbers because acceptance rate and verification cost interact per workload. Speculation value must be measured per deployment not assumed.
