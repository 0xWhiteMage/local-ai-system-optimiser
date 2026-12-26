# Wave: entry 5479 (2026-12-26)

## 5479. shared file backed memory distorts memory accounting and proactive reclaim across control groups because pages charged to one cgroup serve others making container isolation leaky for cache heavy inference — measurement study 5.4 million requests — https://postprint.net/sources/01a2a780-17fb-726a-b0ae-3314adc4de27

- Grade: A- (measurement study, 5.4M requests)
- Bucket: cgroup-evidence. The shared cache isolation leak: page cache sharing across cgroups breaks memory accounting making container memory limits unreliable for inference workloads sharing model files — measured.
