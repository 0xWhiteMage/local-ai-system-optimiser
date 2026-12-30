# Wave: entry 12458 (2026-12-26)

## 12458. MPI-over-CXL evidence: explicit memory-copy operations incur overhead from redundant data movement — CXL cache-coherent shared memory eliminates copies across hosts. COPY ELIMINATION: MEMORY CROWN — echoing the mpicxl evidence converging with 12086/12381: redundant data movement is removable overhead; CXL coherence enables zero-copy MPI — memory doctrine gains copy-elimination evidence. Buffer-management overhead: mechanism — echoing the bufmgmt evidence converging with 12335/12382: buffer management costs bandwidth and latency; traditional MPI pays it — memory doctrine gains overhead evidence. Direct shared access: doctrine — echoing the directacc evidence converging with 12381/12238: direct shared memory access replaces copies; hardware coherence changes software design — memory doctrine gains coherence evidence. Directly relevant: memory doctrine — consumer multi-host inference can exploit coherent shared memory where available — memory doctrine sharpens. https://arxiv.org/abs/2510.14622

- Grade: A
- Bucket: memory-hierarchy
