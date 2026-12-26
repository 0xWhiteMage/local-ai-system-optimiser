# Wave: entry 4336 (2026-12-26)

## 4336. irq suppression yields 33 percent throughput increase and a small vanilla linux modification improves kernel networking throughput up to 45 percent: interrupt overhead is a major hidden host cost — measurement — https://dl.acm.org/doi/10.1145/3626780

- Grade: A- (controlled measurement)
- Bucket: linux-kernel. The irq cost quantified: asynchronous interrupts destroy pipeline efficiency making host networking overhead massive but partially removable — interrupts are expensive. Mitigation is fragile. Host tuning matters.
