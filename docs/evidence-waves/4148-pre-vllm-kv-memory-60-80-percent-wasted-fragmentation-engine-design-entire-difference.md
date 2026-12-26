# Wave: entry 4148 (2026-12-26)

## 4148. pre-vllm serving systems waste 57-80 percent of kv memory on fragmentation and reservation while paged attention wastes only 4 percent: engine memory management is the entire capacity difference — measurement — https://escholarship.org/content/qt9mg145cz/qt9mg145cz.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The memory design dominance quantified: contiguous kv allocation wastes most memory regardless of total capacity making engine architecture not memory size the binding constraint — serving memory is engine-design-determined. Fragmentation is an architectural choice. Paging solved it.
