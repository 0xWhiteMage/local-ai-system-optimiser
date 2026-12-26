# Wave: entry 3056 (2026-12-26)

## 3056. mlx cpu backend achieves only 44 percent of peak memory bandwidth versus 81 percent for gpu on the same silicon: backend dispatch overhead halves achievable bandwidth — controlled measurement — https://arxiv.org/abs/2605.08792

- Grade: A- (peer-reviewed controlled measurement)
- Bucket: apple-silicon. The backend-bandwidth dependency measured on target-class hardware: the same physical dram delivers half the bandwidth depending on which software path touches it — bandwidth is a software outcome, not just a hardware property. Replicates the strix halo kernel-shape finding on apple silicon: quoted bandwidth numbers are properties of the whole stack, and decode engines inherit their backends bandwidth ceiling.
