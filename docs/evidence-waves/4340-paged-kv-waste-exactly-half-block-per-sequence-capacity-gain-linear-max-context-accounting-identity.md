# Wave: entry 4340 (2026-12-26)

## 4340. paged kv cache waste is exactly half a block per sequence and capacity gain over contiguous reservation scales exactly linearly with max context: paging economics are derivable accounting identities not empirical — measurement — https://github.com/v-code01/kvpaging

- Grade: B+ (exact accounting verification)
- Bucket: serving. The paging arithmetic made exact: fragmentation cost and capacity benefit of paging are deterministic functions of block size and context making paging design analytically tractable — waste is exact. Gain is linear. Design is arithmetic.
