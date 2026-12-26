# Wave: entry 3223 (2026-12-26)

## 3223. the python serving frontend costs three times the cpu per streamed token of rust: 51-84 versus 18-26 microseconds — most of the cost is per chunk not per token — measurement — https://www.thesoftwarefrontier.com/p/how-rust-moved-into-the-inference

- Grade: B (controlled measurement)
- Bucket: serving. The frontend-language tax measured: streaming infrastructure cpu cost is dominated by per-chunk event handling — stream-interval coalescing cuts cost nearly 3x at zero model cost. At high token rates the python frontend alone can consume most of a core. Serving cpu provisioning must account for the frontend implementation, not just tokenization.
