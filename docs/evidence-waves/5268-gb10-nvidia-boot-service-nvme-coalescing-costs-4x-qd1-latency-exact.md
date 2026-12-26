# Wave: entry 5268 (2026-12-26)

## 5268. nvidia shipped nvme interrupt coalescing makes qd1 4k reads take 369 percent as long 197 versus 53 microseconds while qd32 is unaffected making the stock storage config latency hostile — controlled ab measurement — https://github.cnmirror.space/evanwtf/local-llm/issues/884

- Grade: A- (controlled A/B measurement, replicated arms)
- Bucket: gb10. The storage default trap: nvidia own boot service degrades small io latency 4x making coalescing detection valuable — measured. high value finding for the doctor.
