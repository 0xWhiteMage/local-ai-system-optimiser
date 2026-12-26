# Wave: entry 3418 (2026-12-26)

## 3418. at 5 percent hot fraction scattered object placement leaves almost no pages entirely cold so the kernel sees a fully active 4gb working set although only 5 percent of bytes are ever touched — measurement — https://arxiv.org/abs/2612.02176

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The reclaim limit quantified: memory savings are determined by object placement not access rates — one hot object per page defeats compression entirely. Packed layout saves 50-70 percent where scattered saves 0-2 percent at identical hotness. Application-level allocation layout is the reclaimability variable the kernel cannot fix.
