# Wave: entry 4129 (2026-12-26)

## 4129. web browsers average 52 milliseconds of fsync syscall latency per page load: synchronous writeback is a pervasive user-visible latency tax invisible in throughput measurements — measurement — https://os.itec.kit.edu/downloads/2025_BA_Besau_Analyzing_Application_Writeback_Behavior.pdf

- Grade: B+ (controlled kernel measurement)
- Bucket: linux-io. The fsync prevalence quantified in real applications: browsers pay tens of milliseconds per page load in durability operations making storage flush behavior a direct user experience factor — writeback configuration is ui latency. Application responsiveness is writeback-bound. Durability costs interactivity.
