# Wave: entry 2673 (2026-12-25)

## 2673. linux distribution defaults diverge systematically: rhel family ships swappiness 30 versus debian family 60 — kernel compile configuration varies staggeringly across distributions — measurement across distros — https://ezrizhu.github.io/cs497/
- Grade: B+ (systematic measurement)
- Bucket: measurement-methodology. The baseline dependence documented: linux default is not a thing — distributions ship different sysctl values and kernel compile configurations for the same knobs. Cross distribution measurement comparisons inherit baseline divergence. Tuning advice must name the distribution baseline it modifies — replication of the no universal default evidence at the distribution layer.
