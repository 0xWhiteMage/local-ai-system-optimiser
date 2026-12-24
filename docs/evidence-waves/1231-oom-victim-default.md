# Wave: entry 1231 (2026-12-24)

## 1231. oom victim selection on desktop linux: systemd user manager defaultoomscoreadjust=200 makes terminal-launched inference servers die first — production incident analysis — https://www.hospedales.com/blog/the-kernel-kills-your-inference-server-first
- Grade: B+ (documented production incident with mechanism traced to systemd defaults)
- Bucket: oom. Why inference servers die first under memory pressure: systemd's user manager sets DefaultOOMScoreAdjust=200, so anything launched from a terminal carries oom_score_adj 200 — killed before system services (0) and even gnome-shell (100). GPU allocation failures appear in the kernel log minutes before the kill but nowhere in application telemetry. The victim-selection hierarchy is installer-configurable and almost never configured.
