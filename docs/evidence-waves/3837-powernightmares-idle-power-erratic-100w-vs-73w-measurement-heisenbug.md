# Wave: entry 3837 (2026-12-26)

## 3837. systems configured for low idle power sometimes remain at 100w versus 73w baseline for seconds after inconspicuous activity with no explicit cause: idle power is erratic and measurement-sensitive — measurement — https://tu-dresden.de/zih/forschung/ressourcen/dateien/projekte/haec/powernightmares.pdf?lang=en

- Grade: A- (measured production anomaly)
- Bucket: linuxpower. The power-management heisenbug documented: measuring the system changes the measurements and idle power states are hysteretic — power optimization validation requires careful methodology because the effect under investigation reacts to observation. Power measurement is not straightforward. Idle power behavior is state-dependent and path-dependent.
