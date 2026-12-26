# Wave: entry 4138 (2026-12-26)

## 4138. host-bound decode serving steps take 120-155ms while device execution takes only 11-28ms: host overhead is 80-90 percent of decode step time making decode a host-cpu problem — measurement — https://doi.org/10.37394/23203.2026.21.56

- Grade: A- (controlled measurement)
- Bucket: serving. The host dominance quantified: when decode is host-bound the actual gpu work is only a tenth of the step time meaning decode optimization is primarily host-side engineering not gpu optimization — decode latency is host latency. Device time is the minority. Serving is host-bound.
