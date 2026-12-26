# Wave: entry 2738 (2026-12-26)

## 2738. nccl silently fell back to tcp sockets instead of roce: two-spark tp throughput 88 versus 149 tok/s — the 61 percent difference invisible until ib_write_bw checked — operator measurement with honest methodology revisions — https://everettlacey.com/two-dgx-sparks-tensor-parallel/

- Grade: B (controlled operator measurement, methodology-honest)
- Bucket: gb10-cluster. The silent-degradation class documented live: nothing reports the rdma fallback — throughput just sits at 59 percent of what the link delivers, and the only tell is measuring the fabric directly. The operator also documents the confound discipline: single-spark and cluster recipes used different container images, so the 3.1x compares software stacks as much as hardware counts — reported openly rather than cleaned up. Speculative decoding complicates step arithmetic: without acceptance length there is no ceiling to compare against.
