# Wave: entry 1460 (2026-12-24)

## 1460. server fan power scales cubically: 3 watts at 20 percent speed becomes 432 watts at 100 percent — nearly matching cpu tdp — server power breakdown measurement — https://hotinfra.org/2026/papers/hotinfra26-final91.pdf
- Grade: A- (controlled PDU-level measurement)
- Bucket: power-management. The cooling cost curve: fan power is cubic in speed — 3W at typical 20% but 432W at full speed on a dual-socket server, nearly matching the CPU TDP itself. Ambient-temperature operation trades fan power against component power nonlinearly, and high-ambient operation even distorts PUE accounting. Thermal management decisions are power-budget decisions measured in hundreds of watts.
