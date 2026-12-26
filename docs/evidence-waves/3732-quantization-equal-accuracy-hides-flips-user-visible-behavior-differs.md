# Wave: entry 3732 (2026-12-26)

## 3732. quantized models with identical benchmark accuracy flip answers correct-to-incorrect in proportion: accuracy hides large behavioral changes visible to end users — measurement — https://proceedings.neurips.cc/paper_files/paper/2024/file/e0e956681b04ac126679e8c7dd706b2e-Paper-Conference.pdf

- Grade: A+ (peer-reviewed measurement)
- Bucket: kv-cache. The quantization evaluation gap documented at neurips: argmax-based accuracy is insensitive to distributional changes so compression degrades behavior while metrics look fine — flips are symmetric so accuracy is unchanged while user experience diverges. Quantization quality requires divergence metrics not accuracy. Compression claims based on accuracy alone are unreliable.
