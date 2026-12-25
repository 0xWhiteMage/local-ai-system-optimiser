# Wave: entry 2153 (2026-12-25)

## 2153. kv cache compression ratio is a poor predictor of end-to-end performance: workload-aware benchmark across quantization pruning merging — compression methods diverge by task type — benchmark study — https://epub.uni-bayreuth.de/id/eprint/9365/1/main.pdf
- Grade: A- (systematic benchmark)
- Bucket: quantization. The compression-method comparison problem documented: papers evaluate on different stacks making cross-comparison meaningless, and the headline metric (compression ratio) doesn't predict what matters. Kivi4 most stable quality, snapkv best long-context throughput — different winners per objective. Reinforces the no-universal-answer pattern inside kv optimization specifically.
