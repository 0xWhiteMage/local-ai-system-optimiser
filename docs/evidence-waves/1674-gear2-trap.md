# Wave: entry 1674 (2026-12-24)

## 1674. high-frequency ddr5 can increase latency through gear-2 mode: memory controller runs at half speed above certain frequencies, and the latency penalty outweighs bandwidth below roughly 7600 mt/s — community measurement consensus — https://linustechtips.com/topic/1557864-should-i-keep-my-ddr5-ram-on-6400-or-6000/
- Grade: C+ (community measurement consensus)
- Bucket: memory-hardware. Faster memory can be slower memory: the controller gear-down transition means DDR5-6400 in 2:1 mode has worse real latency than DDR5-6000 in 1:1 mode. Frequency numbers are not monotonic performance — the memory controller's operating mode is a hidden variable. Corroborates the dmidecode detection's value: configured speed alone does not determine memory performance.
