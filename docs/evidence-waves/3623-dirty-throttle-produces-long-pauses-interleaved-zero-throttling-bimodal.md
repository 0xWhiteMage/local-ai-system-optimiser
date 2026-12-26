# Wave: entry 3623 (2026-12-26)

## 3623. writeback throttling produces several-second pauses interleaved with periods of zero throttling creating a bimodal latency structure rather than smooth rate limiting — measurement — https://hdl.handle.net/2117/329616

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The throttle-shape documented: the control loop oscillates between full speed and full stop rather than settling — tail latency is catastrophic while median is unaffected. Throttle design converts memory pressure into latency bimodality. Buffered-io-dependent inference infrastructure inherits this shape under write pressure.
