# Wave: entry 3194 (2026-12-26)

## 3194. irq and application affinity placement spans 20-39 gbps on identical hardware: same-core placement halves throughput versus same-socket-different-core — measurement — https://www.es.net/assets/pubs_presos/FGCS-Hanford.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-networking. The affinity-performance coupling quantified: cache locality between interrupt processing and application is the dominant network-throughput variable — default placement is essentially random with respect to it. Relevant to serving clusters: rpc network performance depends on placement decisions no os makes correctly by default. Another measured instance of placement-is-performance.
