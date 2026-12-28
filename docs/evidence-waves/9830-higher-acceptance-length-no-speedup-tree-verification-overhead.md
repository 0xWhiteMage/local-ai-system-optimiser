# Wave: entry 9830 (2026-12-26)

## 9830. PASTree production-serving measurement: higher speculative-decoding acceptance lengths do not directly translate into speedup in production serving frameworks because of non-negligible tree verification overhead — the metric the research literature optimises (acceptance length) diverges from the metric deployment needs (wall-clock speedup) once verification cost is accounted, and tree construction using marginal probabilities ranks candidates identically regardless of preceding token, discarding available conditional information. Acceptance length is a proxy metric that saturates: beyond the point where verification cost grows faster than acceptance benefit, improving the proxy makes the system slower. Speculative-decoding comparisons that report acceptance without production verification cost measure the wrong quantity. The gap between research metric and deployment metric is structural, not implementational. https://arxiv.org/abs/2612.38485

- Grade: A-
- Bucket: measurement-validity
