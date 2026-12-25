# Wave: entry 2192 (2026-12-25)

## 2192. two-thirds of guest hugepages on azure amd vms are fake: backed by host base pages — the tlb benefit exists on paper only — probe study across 636 vms — https://cs.hofstra.edu/~jshan/papers/vhuge.pdf
- Grade: A- (cross-cloud probe study)
- Bucket: memory-management. The cloud hugepage illusion quantified at scale: every provider serves fake hugepages — guests pay hugepage costs (alignment, fragmentation) for base-page backing. Correcting backing improves 20.45 percent average. Cloud inference hosts: verify before trusting. The page-size question in vms is not what the guest os reports — it's what the host actually did.
