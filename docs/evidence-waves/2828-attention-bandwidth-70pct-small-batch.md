# Wave: entry 2828 (2026-12-26)

## 2828. attention operator bandwidth utilization stays above 70 percent even at batch 20: batched matrix-vector arithmetic intensity constant irrespective of batch — gqa raises intensity only by group factor — measurement — https://arxiv.org/abs/2405.01814

- Grade: A- (peer-reviewed measurement)
- Bucket: decode-physics. The attention operator measured as pure bandwidth: 70 percent-plus utilization at small batch means the memory system is already the binding constraint — there is little headroom for any optimization except moving fewer bytes. Gqa helps exactly by the sharing factor and no more. Kernel tuning attention is rearranging the deck chairs: byte reduction is the only lever.
