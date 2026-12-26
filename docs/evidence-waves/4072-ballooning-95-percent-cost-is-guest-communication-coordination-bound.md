# Wave: entry 4072 (2026-12-26)

## 4072. balloon memory reclamation spends 95.4 percent of its cost on communication with the guest driver: vm memory management is coordination-bound not mechanism-bound — measurement — https://nllqi2fkfy-prod.usenix.org/system/files/atc23-wang-yaohui.pdf

- Grade: A (usenix atc peer-reviewed)
- Bucket: linux-memory. The ballooning overhead decomposition measured: reclaim latency is dominated by the need to talk to a potentially busy guest making memory reclamation unreliable exactly when the host is under pressure — coordinated memory management fails under load. Memory reclaim is a distributed systems problem. Guest cooperation is the bottleneck.
