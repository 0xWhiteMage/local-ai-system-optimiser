# Wave: entry 5288 (2026-12-26)

## 5288. ollama deliberately allocates only one sockets physical cores on numa systems because cross socket threading causes thrashing making engine defaults topology aware — upstream — https://github.com/ollama/ollama/issues/2929?timeline_page=1

- Grade: B+ (upstream maintainer statement)
- Bucket: linux-cpu. The numa threading decision: engines now default to single socket physical cores validating that cross numa inference is harmful — documented.
