# Wave: entry 5413 (2026-12-26)

## 5413. concurrent cpu and gpu readers on gb10 share a fixed 223-229 gb/s total making host memory bandwidth zero sum between cpu and gpu workloads — controlled microbenchmarks — https://arxiv.org/html/2612.15161

- Grade: A- (controlled microbenchmarks)
- Bucket: gb10. The bandwidth sharing exact: cpu activity directly steals gpu decode bandwidth making quiet cpu operation serving critical on unified memory — measured.
