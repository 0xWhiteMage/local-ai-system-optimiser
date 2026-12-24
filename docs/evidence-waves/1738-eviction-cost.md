# Wave: entry 1738 (2026-12-24)

## 1738. uvm oversubscription eviction triples batch cost and forces three-location migration: eviction destination hard-coded to host memory — fine-grain demand paging analysis — https://dl.acm.org/doi/10.1145/3632953
- Grade: A- (peer-reviewed measurement)
- Bucket: gpu-memory. The oversubscription mechanism quantified: eviction is the dominant cost, not migration, and the hard-coded host destination means GPU-GPU movement physically spans three memory locations. GPU-GPU speedup collapses from significant to 1.17x under oversubscription — interconnect advantages evaporate under memory pressure. Capacity is the first-order variable; everything else is noise below the cliff.
