# Wave: entry 1125 (2026-12-24)

## 1125. kernel tuning guide claims governor 5-15 percent and irq affinity 5-15 percent wins without measurements — kentino — https://kentino.com/uk/pages/linux-kernel-tuning-for-ai-servers-what-actually-moves-the-needle
- Grade: C (vendor blog, no measurement methodology, contradicted by instrumented evidence)
- Bucket: irq-myth. A typical tuning-guide claims table: NUMA placement 10-30%, governor 5-15%, IRQ affinity 5-15% — none with cited measurements. The IRQ claim is directly contradicted by instrumented measurement showing 0.0276% IRQ impact; the governor claim directionally matches controlled evidence but the magnitude is workload-dependent. Filed as an example of the folk-wisdom genre the ledger exists to test.
