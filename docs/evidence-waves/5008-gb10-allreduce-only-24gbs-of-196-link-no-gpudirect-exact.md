# Wave: entry 5008 (2026-12-26)

## 5008. two-node gb10 all-reduce achieves only 24 gb per second of the 196 gbps link because gpudirect rdma is disabled forcing host staging on unified memory making collective bandwidth structurally limited — measurement — https://github.cnmirror.space/evanwtf/local-llm/issues/646

- Grade: B+ (controlled measurement, verified correct)
- Bucket: gb10. The multi-node collective wall: gb10 unified memory prevents gpudirect forcing all collective traffic through host staging at 12 percent of link capacity — structural. tensor-parallel limited.
