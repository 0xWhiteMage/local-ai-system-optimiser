# Wave: entry 5078 (2026-12-26)

## 5078. recovering 4.1gb from kdump crashkernel reservation grows the kv token pool from 262144 to 937984 tokens or 3.58x making memory recovery capacity-multiplicative — measurement — https://www.junczys.net/blog/recovering-4-1-gib-dgx-spark/

- Grade: B+ (controlled measurement on target hardware)
- Bucket: gb10. The memory-capacity multiplier: 4gb reclaimed memory grows kv capacity 3.58x because capacity scales non-linearly at the margin — measured. memory evidence.
