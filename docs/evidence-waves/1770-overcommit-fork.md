# Wave: entry 1770 (2026-12-25)

## 1770. strict overcommit production lessons: preloaded libraries multiply fork commit costs — a tokenizer addition jumped committed memory 1.9 to 6.5 gib in seconds and blocked even ssh with 4.5 gib free — clickhouse operations analysis — https://clickhouse.com/blog/lessons-from-strict-overcommit-on-postgres
- Grade: A- (production incident analysis by major operator)
- Bucket: memory-management. Overcommit policy has fork-multiplied costs invisible in per-process accounting: copy-on-write budgeting means every fork carries the parent's library footprint. The ENOMEM-before-OOM tradeoff measured in production: strict overcommit converts kill-everything events into per-query errors — the correct failure-shape for multi-tenant serving. But commit limits interact with fork architecture in ways that only appear under library growth.
