# Wave: entry 3541 (2026-12-26)

## 3541. major page fault latency medians 262-524 thousand cycles but means around one million because the distribution is tail-heavy with outliers in tens of milliseconds: fault cost is tail-dominated — measurement — https://arxiv.org/html/1811.01412

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The fault-cost distribution characterized: typical mmap or swap refaults cost hundreds of thousands of cycles but the mean is dominated by rare multi-millisecond outliers — average-case provisioning underestimates tail exposure. Memory-access latency budgeting must use percentiles not means. Quantifies the minor-versus-major fault cost asymmetry.
