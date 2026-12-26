# Wave: entry 3422 (2026-12-26)

## 3422. cgroup memory is not reserved as with virtual machines: anonymous memory can evict page cache within the limit and the os can steal page cache from any cgroup — measurement — https://doi.org/10.1109/iccnc.2017.7876184

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The container memory-illusion documented: limits are ceilings not reservations — nothing prevents the host from stripping a container's cache. Inference servers in containers have no memory guarantee at all: only anon pages are sticky. Memory isolation in containers is best-effort not contractual.
