# Wave: entry 5104 (2026-12-26)

## 5104. without resizable bar amd inference decode runs 13.9 versus 37.1 tokens per second because buffers spill into system memory making rebar a 2.7x inference variable — measurement — https://github.com/0xSero/omarchy-local-ai/pull/184

- Grade: B+ (controlled measurement with kernel memory stats)
- Bucket: amd-linux. The rebar criticality exact: missing rebar costs 2.7x decode throughput through gtt spill making rebar detection the highest-value amd diagnostic — measured replicated.
