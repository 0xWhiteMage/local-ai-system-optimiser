# Wave: entry 2760 (2026-12-26)

## 2760. nvidia dgx spark update cuts idle power 32 percent or more through connectx hot-plug detection — vendor firmware behavior measured by press — https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidia-dgx-spark-update-cuts-idle-power-by-32-percent-or-more-hot-plug-detection-on-connectx-nic-makes-for-a-more-efficient-ai-workstation

- Grade: B+ (measured press coverage of vendor behavior)
- Bucket: gb10-power. The connectx idle-power mechanism validated by independent measurement: the nic alone cost a third of idle power until the firmware update added hot-plug detection — exactly the automatic behavior the project documents as already-optimal (never force-remove a cabled adapter). Corroborates both the measurement (idle draw matters at 24-7 operation) and the posture (the fix is firmware-level and automatic; the os correctly does nothing).
