# Wave: entry 4952 (2026-12-26)

## 4952. capping zram at 8 gib with lzo-rle reduces maximum wayland frame time from 162ms to 16.84ms and full memory psi from 337ms to 25ms under memory pressure — production measurement — https://github.com/omacom/omarchy/pull/20033

- Grade: B+ (production measurement)
- Bucket: linux-memory. The zram cap payoff exact: bounded compressed memory eliminates ui freezes making correct zram sizing a 10x responsiveness improvement — measured fix. positive class with bounded config.
