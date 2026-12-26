# Wave: entry 3379 (2026-12-26)

## 3379. swap readahead helps spatial-locality workloads but hurts random-access ones with io request counts multiplying 3.4x when disabled: benefit is access-pattern-dependent — measurement — https://dl.acm.org/doi/fullHtml/10.1145/3631882.3631884

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The swap-readahead tradeoff quantified: prefetching amplifies io for workloads without spatial locality — wrong pages crowd out right ones. Another no-universal-answer knob: default readahead degrees assume locality that many workloads lack. Swap performance is access-pattern-shaped not device-shaped.
