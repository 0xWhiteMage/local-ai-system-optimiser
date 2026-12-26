# Wave: entry 4348 (2026-12-26)

## 4348. the cpu-bound region extends to batch-32 on gh200 versus batch-8 on discrete h100 systems because faster gpu memory completes work within the cpu shadow: faster hardware is more host-limited — measurement — https://arxiv.org/pdf/2504.11750

- Grade: A- (controlled measurement)
- Bucket: serving. The inversion documented: faster gpus are more cpu-limited because they finish faster making host overhead proportionally worse on better hardware — speed exposes host. Improvement inverts. Host is the wall.
