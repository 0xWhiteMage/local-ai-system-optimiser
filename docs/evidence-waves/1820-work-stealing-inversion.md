# Wave: entry 1820 (2026-12-25)

## 1820. kernel-enforced preemption beats application-level priority: switchflow tail improvement up to 19x because thread-pool work stealing is oblivious to job type, causing priority inversion — preemption mechanism measurement — https://doi.org/10.1145/3464298.3493391
- Grade: A- (peer-reviewed measurement)
- Bucket: scheduling. Why application-level priority fails: work-stealing thread pools interleave training and inference regardless of intent — priority inversion is structural, not a bug. Without real preemption, inference waits for full training quanta. Relevant to the protect design space: userspace priority hints cannot control what a work-stealing scheduler interleaves.
