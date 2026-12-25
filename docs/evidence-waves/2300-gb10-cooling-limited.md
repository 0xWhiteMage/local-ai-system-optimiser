# Wave: entry 2300 (2026-12-25)

## 2300. gb10 thermal trips are cooling-limited not power-limited: backwards case fan caused 94-96c — correcting it dropped 18c and unlocked 2500+ mhz sustained — measured — https://github.com/maci0/gb10-thermal-toolkit
- Grade: A- (controlled measurement with mechanism)
- Bucket: gb10-hardware. The gb10 thermal question answered with unusual rigor: power draw peaks at 49-65w against a ~140w budget — power is never the limiter. The limiter is heat removal, and one backwards-mounted case fan made the difference between tripping at 2000mhz and sustaining 2500+. Memory-bandwidth-bound workloads idle-wait on memory at 95 percent util — raising clocks barely raises power. Hardware assembly quality is a performance variable; check airflow before blaming silicon.
