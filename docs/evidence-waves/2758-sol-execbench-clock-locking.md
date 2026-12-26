# Wave: entry 2758 (2026-12-26)

## 2758. speed-of-light kernel benchmarking locks clocks through nvidia-smi at hardware-specific frequencies for reproducibility: 1500mhz for b200 — l2 cleared and fresh tensor addresses per iteration — methodology — https://arxiv.org/abs/2603.19173

- Grade: A- (peer-reviewed methodology)
- Bucket: measurement-methodology. The clock-locking measurement practice codified: reproducible kernel benchmarking requires locked clocks because floating clocks make every measurement a different operating point — plus cache clearing and fresh input addresses per iteration to prevent state carryover. The locked-clock measurement and the floating-clock production reality are different configurations (nvidia's own documentation agrees), so benchmark numbers transfer to production only through the correction term nobody measures. Validates interleaved drift-checked measurement as the honest middle path.
