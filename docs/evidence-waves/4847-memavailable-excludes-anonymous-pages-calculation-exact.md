# Wave: entry 4847 (2026-12-26)

## 4847. memavailable includes free memory and reclaimable file pages but not anonymous pages making the standard availability metric blind to anonymous-memory pressure — documentation — https://doi.org/10.1145/3828523.3857058

- Grade: A- (production analysis)
- Bucket: linux-memory. The availability metric blindspot: memavailable ignores anon memory making inference hosts with large anonymous footprints appear healthier than they are — anon-blind. misleading health. metric caution.
