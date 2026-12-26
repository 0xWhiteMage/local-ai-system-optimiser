# Wave: entry 2846 (2026-12-26)

## 2846. systemd-oomd defaults: memory pressure limit 60 percent sustained 30 seconds before action, swap used limit 90 percent — pressure measured as fraction of time all tasks stalled in 10s window — vendor documentation — https://www.freedesktop.org/software/systemd/man/248/oomd.conf.html

- Grade: A (vendor documentation)
- Bucket: linux-memory. The production-tuned defaults documented: the 60-percent-of-time-all-stalled threshold with a 30-second sustain window is the vendor's calibration between reaction speed and false kills — exactly the psi signal the doctor detection now surfaces. Killing is ordered by reclaim activity not size — the heuristic targets the cgroup causing pressure rather than the largest consumer.
