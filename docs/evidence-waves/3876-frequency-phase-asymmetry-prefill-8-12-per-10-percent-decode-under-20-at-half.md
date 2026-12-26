# Wave: entry 3876 (2026-12-26)

## 3876. every 10 percent gpu frequency reduction increases prefill latency 8-12 percent while a 50 percent reduction costs decode under 20 percent: uniform frequency strategies face a fundamental limitation — measurement — https://www.mdpi.com/2079-9292/15/10/2139

- Grade: B+ (controlled measurement)
- Bucket: power-thermal. Important nuance for clock ceiling promotion: the phase asymmetry is quantified precisely — but the same source argues static frequency is wrong for mixed workloads because continuous batching shifts composition across iterations. A static cap tuned for decode penalizes prefill phases whenever they occur. The evidence supports phase-aware dynamic control not static ceilings — strengthening the experimental verdict for one-shot application while validating the decode-insensitivity mechanism.
