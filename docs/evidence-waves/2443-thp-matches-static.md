# Wave: entry 2443 (2026-12-25)

## 2443. thp often performs as well as static 2mb hugetlbfs: dynamic allocation matches preallocation for most workloads — with none of the reservation cost — peer-reviewed measurement — https://apanwariisc.github.io/publications/micro-2021-trident/trident-micro21.pdf
- Grade: A (micro peer-reviewed)
- Bucket: memory-management. The static-versus-dynamic tradeoff measured: preallocating hugepages rarely beats thp's dynamic allocation — the reservation cost buys little. Where thp is harmful it's the management machinery, not the page size. Sharpens the thp question: the debate is about compaction and churn, not static versus dynamic — validates the experimental target's focus on mode selection.
