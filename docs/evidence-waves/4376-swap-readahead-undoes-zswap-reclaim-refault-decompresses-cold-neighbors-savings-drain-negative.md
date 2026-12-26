# Wave: entry 4376 (2026-12-26)

## 4376. swap readahead undoes compressed memory reclaim because every refault decompresses cold neighboring pages back into ram draining savings from positive to negative: readahead is counterproductive for in-memory compressed swap — measurement — https://arxiv.org/abs/2612.02176

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The readahead-reclaim interference documented: prefetching defeats compression savings making swap readahead harmful for zswap — readahead undoes reclaim. Defaults conflict. page-cluster is the lever.
