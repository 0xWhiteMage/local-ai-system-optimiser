# Wave: entry 2143 (2026-12-25)

## 2143. gb10 flips between hidden fast and slow states: gemv bandwidth 66-80 versus 224-233 gb/s with nvidia-smi reporting identical clocks and zero throttle reasons — states flip every 7-32 seconds — target-hardware reproduction — https://github.com/tonyd2wild/DeepSeek-V4.1-Flash-TP2-and-TP4-DGX-Sparks/issues/1
- Grade: A- (target-hardware reproduction with standalone script)
- Bucket: gb10-platform. A major undocumented gb10 behavior: the gpu silently alternates performance states differing 3x in bandwidth, invisible to every standard telemetry path. Decode steps 63 versus 94ms; tp lockstep means one slow gpu slows the whole cluster. The power-draw difference (14-16 versus 18-23w) is the only observable. Explains irreproducible benchmark variance across operators — and invalidates any gb10 measurement that doesn't control for state.
