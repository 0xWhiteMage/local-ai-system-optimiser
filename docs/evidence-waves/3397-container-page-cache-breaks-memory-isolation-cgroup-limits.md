# Wave: entry 3397 (2026-12-26)

## 3397. containers utilize more memory than their cgroup limit through page cache effectively breaking memory isolation while eviction costs slow containerized applications — measurement — https://academic.hep.com.cn/fcs/EN/10.1007/s11704-022-2455-0

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The container memory-isolation gap documented: shared page cache is charged to whoever touches it — cgroup memory limits do not bound actual consumption. Inference servers in containers can both exceed their apparent budget and be evicted beneath. Container memory accounting is not container memory control.
