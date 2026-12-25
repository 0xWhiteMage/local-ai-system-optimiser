# Wave: entry 1974 (2026-12-25)

## 1974. request scheduling quality worth 2-2.9x end-to-end latency and 84 percent preemption-loss reduction: round-robin fails because sequence-length variance unbalances load — llumnix measurement — https://arxiv.org/abs/2406.03243
- Grade: A- (controlled trace-driven measurement)
- Bucket: serving-reliability. Load balancing in inference serving is not round-robin-count but work-aware: sequence length variance means equal request counts are unequal loads. The 26.6x prefill-latency spread between naive and work-aware scheduling quantifies engine scheduler quality as the dominant serving variable once more.
