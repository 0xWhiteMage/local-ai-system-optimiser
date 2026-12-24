# Wave: entry 1160 (2026-12-24)

## 1160. quantization gain is acceptance-dependent: fresh generation 1.46x, edit-heavy 1.26-1.35x; weight-only nvfp4 prefill slower — spark.0xbakeer measurements — https://spark.0xbakeer.com/RESULTS.html
- Grade: B+ (controlled live-server measurement, acceptance-instrumented, workload-paired)
- Bucket: quantization-format. On GB10 vLLM: fresh generation gains more from quantization than edit-heavy (1.46x vs 1.26-1.35x) because low-acceptance drafting executes more bandwidth-bound full passes — precisely what fewer weight bytes fixes. Weight-only NVFP4 through the Marlin kernel halves prefill rate (1129 vs 1975 input tok/s) while improving decode — the prefill/decode inversion is kernel-path, not precision, driven.
