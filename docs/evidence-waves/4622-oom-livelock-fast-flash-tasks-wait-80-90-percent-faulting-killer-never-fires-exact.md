# Wave: entry 4622 (2026-12-26)

## 4622. on fast flash systems the kernel oom killer never fires even as tasks wait 80-90 percent of the time faulting because there is always clean cache to reclaim making the kernel oom a livelock not a protection — production measurement — https://lwn.net/Articles/753840/

- Grade: A (production measurement, Meta/Facebook)
- Bucket: linux-memory. The oom livelock documented: modern fast storage makes reclaim always nominally successful so the kernel never kills while the system thrashes — kernel oom never fires. 80-90 percent stalls. Userspace oomd required.
