# Wave: entry 2942 (2026-12-26)

## 2942. mistral 7b decode on gb10 reads 13.47 gib per token — weights plus kv cache — at 83 percent of specified memory bandwidth measured live through l2 sector counters: decode bytes-per-token is measurable and matches the bandwidth model — direct measurement — https://arxiv.org/html/2611.29915

- Grade: A- (direct measurement on target hardware)
- Bucket: gb10. The decode-bandwidth model validated end to end on target hardware: measured bytes per token match weights-plus-kv arithmetic and effective bandwidth reaches 83 percent of spec — the theoretical decode speed ceiling is real and measurable live without attaching to the workload. Confirms decode optimization on gb10 is byte-reduction not bandwidth-increase: quantization and kv compression are the only levers.
