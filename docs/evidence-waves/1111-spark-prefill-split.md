# Wave: entry 1111 (2026-12-24)

## 1111. dgx spark vs m3 ultra: spark 3.8x faster prefill, apple faster dense generation — EXO/harris-oldroyd compilation — https://harrisoldroyd.com/local-ai/dgx-spark-gb10-for-local-llms/
- Grade: B (compiled measurements, secondary source with originals cited)
- Bucket: platform-character. EXO's Llama-3.1-8B FP16 test: DGX Spark prefills an 8K prompt in 1.47s (~3.8x faster than M3 Ultra) while Apple's 819 GB/s bandwidth wins dense decode — compute-vs-bandwidth asymmetry defines the platform split: Spark is a prefill machine, high-bandwidth Apple Silicon is a decode machine.
