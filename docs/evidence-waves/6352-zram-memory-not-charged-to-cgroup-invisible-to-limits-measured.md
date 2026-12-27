# Wave: entry 6352 (2026-12-26)

## 6352. controlled measurement finds zram memory is not charged to the cgroup that caused it letting a process at its 1gb limit consume another 1.5gb through compression making compressed memory a second cgroup enforcement hole — controlled measurement — https://veldica.com/blog/cgroup-v2-memorymax-measured

- Grade: B+ (controlled measurement)
- Bucket: linux-evidence. Compressed memory evidence hardened: zram escapes cgroup accounting entirely reinforcing the read only posture since even correctly configured zram subverts memory isolation — compressed memory evidence.
