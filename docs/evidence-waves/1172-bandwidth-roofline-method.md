# Wave: entry 1172 (2026-12-24)

## 1172. decode ceiling estimation by bandwidth division: measured bandwidth divided by per-token bytes predicts the roofline — pondhouse methodology — https://www.pondhouse-data.com/blog/strix-halo-llama-cpp-local-ai-tuning
- Grade: B+ (methodology explicit in controlled tuning study)
- Bucket: measurement-methodology. The reference-rate method: divide measured memory bandwidth by GB read per token to bound decode throughput before tuning anything — giving a hardware ceiling against which engine settings are judged. On Strix Halo the GPU copies at 82% of spec while CPU STREAM manages only 39.6%, so the roofline depends on which engine path moves the bytes.
