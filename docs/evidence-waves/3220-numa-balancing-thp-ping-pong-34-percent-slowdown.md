# Wave: entry 3220 (2026-12-26)

## 3220. numa balancing with transparent hugepages moves pages back and forth between domains as whole 2mb blocks: 240gb migrated in one simulation with zero net placement improvement and 34 percent slowdown — measurement — https://arxiv.org/abs/2607.22275

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The numa-balancing pathology quantified: coarse-grained hugepage migration amplifies the ping-pong failure mode — each wrong move costs 512x a base page and observational delay guarantees misreads. Balancing can be actively harmful when access is genuinely shared across nodes: the mechanism assumes locality that does not exist. Another replication that memory-layout automation requires workload knowledge the kernel lacks.
