# Wave: entry 3337 (2026-12-26)

## 3337. standard benchmark preconditioning consistently leaves memory at 99 percent fragmentation index with 183gb free: fragmented-but-free is the normal production state — measurement — https://www.usenix.org/system/files/atc22-mansi.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The fragmentation baseline documented: after realistic preconditioning essentially no contiguity survives despite abundant free memory — hugepage allocation in production is fighting a losing battle from the start. Replicates the meta fleet finding with mechanism. Explains why thp evaluation must use preconditioned systems: fresh-boot measurements are measuring a different machine.
