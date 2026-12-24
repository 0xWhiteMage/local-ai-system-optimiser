# Wave: entry 1739 (2026-12-24)

## 1739. linux 7.0 lazy preemption 50 percent postgresql regression turned out to be a thp interaction: preemption frequency sidelines userspace spinlock holders, and the trigger requires large shared memory without huge pages — lwn analysis — https://lwn.net/Articles/1067029/
- Grade: A- (kernel maintainer root-cause analysis)
- Bucket: scheduler. A configuration-interaction regression story: the scheduler change alone was not the regression — it only bites when userspace spinlocks meet delayed preemption in a huge working set lacking hugepages. Userspace-spinlock software (databases, some inference engines) has a hidden dependency on preemption frequency that scheduler policy changes expose. Regressions reported against kernel versions may be configuration interactions invisible to the reporter.
