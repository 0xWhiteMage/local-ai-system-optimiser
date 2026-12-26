# Wave: entry 4432 (2026-12-26)

## 4432. pure decode tpot remains relatively flat while queue times and prefill compute degrade exponentially in loaded systems making decode-only metrics structurally blind to saturation — measurement — https://arxiv.org/abs/2605.24217

- Grade: B+ (controlled measurement)
- Bucket: serving. The metric blindness documented: decode latency cannot detect overload because saturation appears in queue and prefill first making per-token decode metrics misleading — decode hides saturation. Queue degrades first. Metrics mislead.
