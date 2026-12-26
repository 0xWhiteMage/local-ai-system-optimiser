# Wave: entry 2757 (2026-12-26)

## 2757. systemd-oomd vendor documentation: swap highly recommended because it gives the system enough time swapping pages for oomd to react — without swap the system livelocks too quickly for userspace response — vendor documentation — https://www.freedesktop.org/software/systemd/man/latest/systemd-oomd.service.html

- Grade: A (vendor documentation)
- Bucket: linux-memory. The swap-as-reaction-time mechanism documented officially: swap's value for memory management is not capacity but time — the swapping delay is what lets userspace daemons observe and act before the livelock. No-swap systems skip the degradation phase and go straight to collapse, faster than any monitor can respond. Reframes swap configuration from a performance question to an observability-window question — and validates the doctor's compressed-swap advisory as resilience infrastructure, not just capacity.
