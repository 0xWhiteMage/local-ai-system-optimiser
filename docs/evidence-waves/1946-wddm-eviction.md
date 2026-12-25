# Wave: entry 1946 (2026-12-25)

## 1946. windows wddm silently evicts idle gpu weights within 1.5 seconds when commit headroom exists: next request pays full reload — ping keep-alives ineffective — driver behavior undocumented — operator measurement — https://github.com/ggml-org/llama.cpp/issues/32124
- Grade: B+ (detailed operator measurement)
- Bucket: memory-management. Idle-eviction as a hidden serving cost: the driver demotes device-local allocations based on commit headroom, invisible to the application — ttft median triples on the next request. Keep-alive pings do not prevent it. Relevant beyond windows: any memory-management layer that reclaims idle-but-wanted resources creates this sawtooth. Linux uma doesn't have this exact mechanism but memory pressure produces the same shape via swap/reclaim. Evidence that residency is never guaranteed by the os — measurement must verify.
