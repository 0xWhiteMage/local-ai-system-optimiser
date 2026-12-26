# Wave: entry 3836 (2026-12-26)

## 3836. core c-states save up to 80 percent of idle processor power but deep sleep wake-up latency measurably degrades tail latency in warehouse-scale applications — measurement — https://skanev.org/papers/iiswc14ep.pdf

- Grade: A- (production measurement)
- Bucket: linuxpower. The idle-state tradeoff quantified at warehouse scale: power savings shrink from 72 to 15 percent as load rises — deep states cost latency through wake-up time while shallow states save little. The correct policy is load-dependent making static cstate configuration wrong most of the time. Power management is not free latency-wise.
