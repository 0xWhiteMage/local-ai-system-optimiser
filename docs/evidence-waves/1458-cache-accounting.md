# Wave: entry 1458 (2026-12-24)

## 1458. containers exceed their memory limits through page cache accounting loopholes: precise per-container cache control materially improves performance — empirical container study — https://academic.hep.com.cn/fcs/EN/10.1007/s11704-022-2455-0
- Grade: A- (controlled empirical study)
- Bucket: containers. The accounting hole quantified: shared page cache lets containers use more memory than their cgroup limit — breaking isolation — while eviction pressure slows applications unpredictably. Splitting private/shared accounting and evicting on-demand materially improves performance. cgroup memory semantics are leaky abstractions: measured behavior diverges from configured intent.
