# Wave: entry 3972 (2026-12-26)

## 3972. thp benefits are negated under memory offloading because khugepaged refuses promotion in regions with more than 64 swapped pages: tlb miss costs of 12.7 percent average persist despite thp — measurement — https://dl.acm.org/doi/pdf/10.1145/3830422.3830432

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The thp-swap interaction documented: memory pressure mechanisms and hugepage mechanisms actively defeat each other — swapped regions never repromote so thp benefits evaporate exactly when memory management matters most. Thp and reclaim are antagonistic subsystems. Confirms thp negative verdict under pressure.
