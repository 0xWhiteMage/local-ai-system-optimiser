# Wave: entry 4729 (2026-12-26)

## 4729. production inference input lengths follow pareto fat-tailed distributions with means near 20k tokens while outputs average only 617 making serving capacity planning dominated by input-tail memory pressure — production measurement — https://arxiv.org/html/2505.09999v3

- Grade: A (production measurement, billions of requests)
- Bucket: serving. The length asymmetry at production scale: inputs are 30x longer than outputs on average with fat upper tails making kv capacity planning input-tail-driven not output-driven — 20k input vs 617 output. tail-dominated. capacity arithmetic.
