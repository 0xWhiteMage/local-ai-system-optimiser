# Wave: entry 2899 (2026-12-26)

## 2899. iogpu.wired_limit_mb guidance: measure your own machine rather than trusting the 75 percent rule of thumb — measured 78 percent on m2 max, close enough to sound right and wrong enough to matter — operator documentation — https://modelpiper.com/blog/iogpu.wired-limit-mb-mac

- Grade: B (operator documentation)
- Bucket: apple-memory. The measurement-over-folklore discipline applied to the macgpu knob itself: the folklore figure varies per machine by enough to matter at the margin — two gigabytes wrong when capacity-planning. The correct headroom is measured per host, exactly what the macgpu target implements. Also documented: the sysctl default of zero means unset, not zero limit — reading kernel state requires knowing the encoding.
