# Wave: entry 1874 (2026-12-25)

## 1874. kernel core operations have worsened over years: select 100 percent slower than two years prior, and 8 of 11 regression sources are reconfigurable — redis speeds up 56 percent when they're disabled — kernel evolution analysis — https://doi.org/10.1145/3341301.3359640
- Grade: A (peer-reviewed longitudinal analysis)
- Bucket: kernel-version. The counterweight to upgrade-always: security mitigations and unoptimized features steadily tax core operations, and the same kernel performs vastly differently depending on configuration. Most slowdowns are configuration-avoidable — kernel configuration is a first-order performance surface independent of kernel version. Mitigation tuning is prohibited in this project for good reason, but the measurement explains why identical hardware diverges across distros: distro kernel configuration IS performance policy.
