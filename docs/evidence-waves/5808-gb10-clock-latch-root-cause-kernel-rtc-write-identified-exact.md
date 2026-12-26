# Wave: entry 5808 (2026-12-26)

## 5808. the gb10 clock latch failure locking clocks until physical power disconnect has its root cause identified as the kernel automatic hardware clock write triggered when ntp synchronization completes making stock time synchronization a reliability hazard — reproducible production root cause analysis — https://github.com/kindlingai/kindling-spark-os/issues/12

- Grade: B+ (production root cause analysis)
- Bucket: gb10-evidence. Clock latch root cause found: the stuck clock failure requiring physical power disconnect traces to the kernel rtc write path making timesyncd configuration a reliability critical setting on gb10 — production root caused.
