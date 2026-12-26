# Wave: entry 4948 (2026-12-26)

## 4948. amd epyc frequency ramp to peak turbo takes 16.2 milliseconds meaning any transaction completing within that window never benefits from turbo making short-request serving frequency-insensitive — measurement — https://anandtech.lostweb.net/show/15715/2/

- Grade: A- (controlled measurement, AnandTech)
- Bucket: linux-power. The ramp latency floor: frequency scaling cannot respond to sub-16ms work making interactive burst performance independent of governor speed — structural lag. short requests bypass turbo.
