# Wave: entry 4673 (2026-12-26)

## 4673. the linux overcommit heuristic double counts swap slots and admits in kernel documentation that complex factors are hoped to balance out making default allocation admission approximate not rigorous — vendor documentation — https://kernel.org/doc/gorman/html/understand/understand030.html

- Grade: A (vendor documentation)
- Bucket: linux-memory. The overcommit admission approximate: the default heuristic knowingly double-counts and hopes factors balance making malloc-success no guarantee of future memory availability — heuristic void. malloc lies. oom inherits.
