# Wave: entry 1830 (2026-12-25)

## 1830. prolonged throttling degrades ttft 2.43x while tpot only 1.11x — and frequencies recover only after restart: built-in throttling is reactive, activating after headroom is consumed — therme edge measurement — https://arxiv.org/abs/2610.00267
- Grade: A- (controlled sustained measurement)
- Bucket: thermals. The throttle-latch corroborated again with asymmetry quantified: prefill suffers over twice the degradation of decode because compute-bound phases need the clocks that throttling removes. Thermal protection activates after the headroom is spent — reactive by design. For decode-heavy homelab use the throttle costs less; for long-context prefill it dominates. Another brick in the preventive-cap wall: staying below the trip point preserves prefill throughput that reactive throttling would sacrifice.
