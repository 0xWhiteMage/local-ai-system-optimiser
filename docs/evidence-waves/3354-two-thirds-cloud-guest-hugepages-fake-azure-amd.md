# Wave: entry 3354 (2026-12-26)

## 3354. two-thirds of sampled guest hugepages on azure amd vms are backed by host base pages making them fake: cloud thp benefits are illusory at every provider — measurement — https://cs.hofstra.edu/~jshan/papers/vhuge.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: virtualization. The cloud hugepage trap documented: guest thp only helps if the host backs it with real hugepages — aws azure gcp all show fake backings. Memory contiguity is consumed by prior tenants invisible to the guest. Hugepage evaluation inside cloud vms measures host fragmentation state not the technique. Another layer of measurement context dependence.
