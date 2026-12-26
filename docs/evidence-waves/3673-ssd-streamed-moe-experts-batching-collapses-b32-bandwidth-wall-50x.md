# Wave: entry 3673 (2026-12-26)

## 3673. batching expert-streamed decode scales only to batch-8 then collapses at batch-32 because contention degrades the already-50x-insufficient ssd bandwidth: no software removes the bandwidth wall — measurement — https://arxiv.org/abs/2608.18261

- Grade: B+ (controlled measurement)
- Bucket: inference-physics. The bandwidth-wall negative result documented with pre-registration: usable inference needs 120 gb/s where the ssd delivers 2.4 — the 50x gap is physics not configuration. Batching theory predicts scaling but measured aggregation peaks then falls because queueing destroys the union-of-experts benefit. Honest negative evidence of the highest class.
