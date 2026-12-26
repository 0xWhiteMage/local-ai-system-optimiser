# Wave: entry 4902 (2026-12-26)

## 4902. same-build llama.cpp comparison shows dgx spark generation 69.5 versus 59.4 tok on strix halo but prompt processing 2323 versus 1313 making the gb10 prefill advantage nearly 2x while decode is close — measurement — https://petronellatech.com/blog/dgx-spark-vs-strix-halo-vs-gorgon-halo-local-llm-benchmarks/

- Grade: B (controlled cross-platform measurement, same build/files)
- Bucket: gb10. The cross-platform shape: gb10 compute advantage shows in prefill not decode because decode is bandwidth-bound on both making memory bandwidth the decode equalizer — prefill compute. decode bandwidth. architectural.
