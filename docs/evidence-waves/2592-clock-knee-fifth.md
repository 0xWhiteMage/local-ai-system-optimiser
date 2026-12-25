# Wave: entry 2592 (2026-12-25)

## 2592. gb10 clock knee replicated fifth time with full sweep: 2200 megahertz costs 1 percent decode and 36 percent power, thermal throttle eliminated, prefill cost 3.9 percent — stock power limited to 2455 not the 3003 spec — operator measurement tp2 cluster — https://github.com/agjs/gb10-clock-cap
- Grade: A- (operator measurement on target hardware)
- Bucket: gpu-power. The most complete replication of the clock knee yet: full sweep with drift checking on a two node gb10 cluster in production serving. 2200 confirmed as the knee, decode noise, power down by a third, thermal margin doubled. Also documents that stock clocks are power limited well below spec — the cap is a smaller reduction than spec sheets suggest. The gpu clock ceiling evidence is now quintuple replicated cross system on target hardware — yet remains workload mix dependent through prefill, correctly user selectable.
