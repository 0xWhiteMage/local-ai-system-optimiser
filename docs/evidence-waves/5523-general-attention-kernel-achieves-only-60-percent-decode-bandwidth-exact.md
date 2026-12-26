# Wave: entry 5523 (2026-12-26)

## 5523. flashattention4 decode achieves only 4.8 of 8.0 tb/s hbm bandwidth on gb200 while a decode specialized kernel reaches 94 percent making kernel shape specialization worth over half again the bandwidth — vendor documentation measurement — https://docs.nvidia.com/cutlass/latest/media/docs/cpp/efficient_blackwell_attention_decode.html

- Grade: A (vendor documentation + measurement)
- Bucket: serving-evidence. HIGH VALUE the kernel specialization gap: general attention kernels waste 40 percent of decode bandwidth making engine kernel choice a first order decode variable — vendor measured.
