# Wave: entry 1438 (2026-12-24)

## 1438. cold-start decomposition: image pull model load and runtime init are separately optimizable — naive configurations waste most of the startup budget — decomposition analysis — https://doi.org/10.15662/ijrai.2023.0602008
- Grade: B+ (controlled decomposition)
- Bucket: serving-economics. Replica cold-start is a sum of separately attackable parts: image pull, weight loading, and runtime initialization each contribute — and naive configurations spend most of the budget on the wrong parts. Startup optimization is engineering on each term, not a monolithic tax: pre-pulled images and memory-mapped weights attack different terms.
