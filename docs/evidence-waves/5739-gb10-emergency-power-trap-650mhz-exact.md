# Wave: entry 5739 (2026-12-26)

## 5739. gb10 gpu can trap in an emergency low power state locking clocks at 650mhz and 15w with an artificial 50 celsius t limit despite cool operation making silent severe performance loss detectable only by throttle reason monitoring — reproducible user measurement — https://forums.developer.nvidia.com/t/dgx-spark-grace-blackwell-gb10-performance-drop-gpu-trapped-in-15w-650mhz-loop-with-50-c-artificial-t-limit-temp/370304

- Grade: B (reproducible user measurement)
- Bucket: gb10-evidence. The hidden throttle trap: gb10 can silently lock at quarter speed clocks with no thermal cause making throttle reason detection a high value read only diagnostic candidate.
