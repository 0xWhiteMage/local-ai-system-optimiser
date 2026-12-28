# Wave: entry 9778 (2026-12-26)

## 9778. Proof plus empirical measurement on 34,560 tagged network minutes: an intrusion detector that admits only non-alerts to its calibration buffer cannot raise its threshold on any score path — alerts never enter the reference set, so the buffer fills with whatever passes, and false-positive rate explodes from 1.962% when all scores are admitted to 47.226% when only non-alerts are, a 24x degradation on identical data. Self-calibrating detection has a circularity failure mode: the reference distribution is conditioned on the detector own output, so drift toward leniency is invisible to the detector itself. Adaptive thresholds need external ground truth or unbiased admission — a monitor calibrated on its own non-alerts is measuring its own permissiveness, not the traffic. https://arxiv.org/abs/2612.33675

- Grade: A
- Bucket: measurement-validity
