# Wave: entry 3528 (2026-12-26)

## 3528. scattered object placement collapses proactive memory reclaim savings to 0-2.6 percent once hot fractions reach 5-20 percent because nearly every page pins at least one hot object while packed layout saves 40-70 percent — measurement — https://arxiv.org/abs/2612.02176

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The hotness-fragmentation magnitude quantified: memory savings differ 15-25x between packed and scattered layouts at identical access frequencies — placement dominates hotness in determining reclaimability. Application memory layout is the single largest reclaim-efficiency variable and it is invisible to the kernel. Confirms the earlier hotness-fragmentation finding with dollar magnitudes.
