# Wave: entry 2993 (2026-12-26)

## 2993. dgx spark firmware enforces power limits that can only be lowered never raised: sys total cap 150w against nvidia 231 maximum — driver exposes firmware budget page with floor and ceiling — community driver measurement — https://github.com/christopherowen/dgx-spark-power-control

- Grade: B+ (community driver documentation)
- Bucket: gb10. The power-limit architecture on target hardware documented: firmware owns enforcement, caps are ratchets not free variables, and nvidia absolute maximum exceeds the shipping default. Power budgeting on gb10 is firmware-mediated with asymmetric control — validates the clock-ceiling approach over power-cap approaches since caps have firmware floors and one-directional semantics.
