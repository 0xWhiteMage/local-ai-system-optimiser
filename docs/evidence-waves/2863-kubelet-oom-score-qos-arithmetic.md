# Wave: entry 2863 (2026-12-26)

## 2863. kubernetes oom protection arithmetic documented: guaranteed pods get oom_score_adj minus 997, besteffort plus 1000 — eviction order is requests-exceeded then priority then usage ratio — vendor documentation — https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/

- Grade: A (vendor documentation)
- Bucket: virtualization. The container-platform memory-protection design documented: eviction protection is a qos-class arithmetic not a fixed ordering — burstable pods are scored by how much they exceed requests, so under-requesting is itself a protection strategy. Inference pods misconfigured as burstable with tiny requests are first in line exactly when memory pressure arrives. Deployment configuration determines kill ordering before any runtime behavior matters.
