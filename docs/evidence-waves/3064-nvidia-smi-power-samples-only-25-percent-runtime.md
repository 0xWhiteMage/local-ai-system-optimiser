# Wave: entry 3064 (2026-12-26)

## 3064. nvidia-smi power readings sample only 25 percent of runtime on a100 and h100: millisecond power behavior is invisible in the standard telemetry — measurement — https://arxiv.org/abs/2312.02741

- Grade: B+ (controlled measurement)
- Bucket: measurement-methodology. The power telemetry blind spot quantified: three quarters of the time the gpu power state is unmeasured — transient power behavior never appears in operator dashboards. Explains part of the power-utilization decoupling evidence: the instruments themselves filter what operators can see. Power measurement requires validation against the sampling model, not just the sensor.
