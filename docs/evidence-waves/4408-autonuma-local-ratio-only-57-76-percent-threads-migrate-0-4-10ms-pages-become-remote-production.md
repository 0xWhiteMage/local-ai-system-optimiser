# Wave: entry 4408 (2026-12-26)

## 4408. autonuma achieves only 57.76 percent local access ratio because threads migrate between sockets in 0.4-10ms making migrated pages remote again quickly — production measurement — https://arxiv.org/html/2411.01460

- Grade: A (production measurement, Baidu warehouse-scale)
- Bucket: linux-memory. The migration futility documented: thread lifetimes shorter than migration benefit horizon make page migration structurally self-defeating — migration is futile. Threads move faster. Pages chase threads.
