# Wave: entry 3662 (2026-12-26)

## 3662. linux splits hugepages into base pages under memory pressure because swap only supports regular pages: 5k hugepages split in five minutes contributing to 55-second jvm pauses — measurement — https://www.jsoftware.us/vol11/200-JSW15132.pdf

- Grade: B+ (production measurement)
- Bucket: linux-memory. The thp-swap mutual destruction documented: memory pressure converts hugepages back to base pages so the exact conditions where memory management matters most destroy the optimization — fragmentation and pressure feed each other. Swap effectiveness and hugepage persistence are fundamentally incompatible. Production pauses reached 55 seconds.
