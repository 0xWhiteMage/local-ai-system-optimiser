# Wave: entry 3142 (2026-12-26)

## 3142. pre-pagedattention serving systems waste up to 80 percent of kv memory: effective memory as low as 20.4 percent from reservation internal and external fragmentation — measurement — https://arxiv.org/abs/2309.06180

- Grade: A (peer-reviewed measurement)
- Bucket: kv-cache. The original pagedattention motivation quantified: static reservation wasted most memory three ways — future-token slots never filled, overprovisioned maximum lengths, and allocator fragmentation. Explains why paged allocation was the single largest serving capacity advance: it attacked memory waste, not compute. Capacity engineering is mostly waste elimination.
