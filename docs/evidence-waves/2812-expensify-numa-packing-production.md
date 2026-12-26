# Wave: entry 2812 (2026-12-26)

## 2812. expensify production numa incident: kernel packs memory into fewest nodes then threads miss on every new allocation once working set overflows one node — fixed by interleaving and disabling autonuma — production incident writeup — https://use.expensify.com/blog/how-expensify-achieves-concurrency-with-numa-balancing

- Grade: B+ (production incident)
- Bucket: numa. The packing pathology documented at scale: the kernel's default memory packing is optimal only while the working set fits one node — past that threshold every allocation becomes a remote miss, and autonuma's corrective migration makes it worse by re-packing. The correct configuration flips at a capacity threshold: small working sets want packing, large ones want interleaving. Static numa advice fails both directions.
