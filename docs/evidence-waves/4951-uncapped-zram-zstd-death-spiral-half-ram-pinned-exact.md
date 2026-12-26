# Wave: entry 4951 (2026-12-26)

## 4951. uncapped zram with zstd compression causes a memory death spiral because mixed pages compress at only 1.6-1.9:1 pinning over half of ram in unswappable pools producing 600-923ms freezes and 8 second psi stalls — production measurement — https://github.com/omacom/omarchy/pull/20033

- Grade: B+ (production measurement, Omarchy, multiple systems)
- Bucket: linux-memory. The zram death spiral: uncapped compressed memory self-amplifies because compressed pages are unswappable making zram sizing critical not optional — measured disaster. cap mandatory. omarchy-relevant.
