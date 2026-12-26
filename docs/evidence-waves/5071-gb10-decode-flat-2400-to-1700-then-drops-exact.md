# Wave: entry 5071 (2026-12-26)

## 5071. decode throughput stays flat 51.3 to 49.8 tokens per second from 2400 down to 1700mhz then drops to 34.9 at 800 making the decode clock insensitivity real but bounded — measurement — https://forums.developer.nvidia.com/t/lets-optimize-dgx-spark/387929/5

- Grade: B+ (controlled measurement)
- Bucket: gb10. The flat region exact: decode is clock-insensitive across 1700-2400mhz validating memory-bound physics but the floor exists — bounded. replication.
