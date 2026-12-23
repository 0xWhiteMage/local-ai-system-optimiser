# Wave: entries through 540 (2026-12-24)

540. cgroup memory pitfalls + memory.high production throttling (A- two independent organisations): cgroup memory limits are not reservations — anon memory evicts page cache within a cgroup; Neon's production experience: memory.high throttling is hard to avoid and counts tmpfs/page-cache, abandoned for polling. Soft memory limits behave unlike operators expect
