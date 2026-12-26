# Wave: entry 4088 (2026-12-26)

## 4088. optimal chunked-prefill size is determined by the workload prefill-decode ratio: smaller chunks piggyback more decodes at lower prefill efficiency making chunk size a workload-matched parameter — measurement — https://arxiv.org/pdf/2308.16369

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The chunk size dependency quantified: correct prefill chunking requires knowing the workload mix in advance making static configuration wrong for changing traffic — engine scheduling parameters are workload-dependent by construction. Chunk size is a traffic decision. Static configuration is wrong for mixed workloads.
