# Wave: entry 1953 (2026-12-25)

## 1953. thp under memory pressure enters a split-collapse cycle: 10gb split for swapping in 5 minutes while khugepaged scans to re-collapse — jvm production pauses root-caused — production analysis — https://doi.org/10.17706/jsw.11.10.1008-1025
- Grade: B+ (production incident analysis)
- Bucket: memory-management. The thp pressure pathology documented: memory pressure splits hugepages for swapping while khugepaged simultaneously collapses them back — a churn cycle burning cpu and causing large pauses, invisible unless you know to look. The mechanism is inherent to thp+pressure interaction, not configuration error. On memory-constrained inference hosts this cycle is exactly what the conservative default avoids — mechanism evidence for the thp target's never-on-constrained-systems posture.
