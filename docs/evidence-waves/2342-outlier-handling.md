# Wave: entry 2342 (2026-12-25)

## 2342. kv quantization quality depends on outlier handling not bitwidth alone: kivi stable because outlier-aware, rotation methods lose global-context tasks — benchmark — https://epub.uni-bayreuth.de/id/eprint/9365/1/main.pdf
- Grade: A- (systematic benchmark)
- Bucket: quantization. The quantization-method anatomy: what matters is how outliers are handled, not the nominal precision. Methods retaining all tokens at reduced precision beat structural compression for global-synthesis tasks. Quantization quality is algorithm-detail-dependent — bit-width comparisons across methods are meaningless without the outlier story.
