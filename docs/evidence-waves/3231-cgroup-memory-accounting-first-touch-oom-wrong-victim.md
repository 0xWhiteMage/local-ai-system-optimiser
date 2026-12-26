# Wave: entry 3231 (2026-12-26)

## 3231. cgroup memory accounting charges shared pages to the first toucher: production incident killed the wrong container because accounting blamed the accessor not the owner — measurement — https://www.usenix.org/system/files/srecon21_slides_ahammed.pdf

- Grade: B+ (production incident analysis)
- Bucket: linux-memory. The container accounting trap documented: page cache attribution follows first-touch not usage — a container can be oom-killed for memory another container actively uses. Explains mysterious container oom kills on inference hosts: memory accounting is not memory responsibility. Container memory limits are inherently approximate for shared-file workloads like model serving.
