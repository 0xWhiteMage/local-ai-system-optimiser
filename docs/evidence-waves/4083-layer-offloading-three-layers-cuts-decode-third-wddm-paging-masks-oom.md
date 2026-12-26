# Wave: entry 4083 (2026-12-26)

## 4083. offloading just three model layers cuts decode throughput by a third and near-total offloading costs 84-88 percent while extending context only 2.54x: pcie offload is a last-resort capacity extension — measurement — https://kth.diva-portal.org/smash/get/diva2:2109971/FULLTEXT01.pdf

- Grade: B+ (systematic academic measurement)
- Bucket: serving. The offload decode penalty quantified: decode costs dwarf prefill costs because every token re-reads offloaded weights across pcie making partial offload a steep trade not a free extension — capacity extensions are bandwidth loans. Offloading is decode-destructive. Memory extension costs speed quadratically.
