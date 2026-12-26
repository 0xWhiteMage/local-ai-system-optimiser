# Wave: entry 4139 (2026-12-26)

## 4139. swap readahead hit ratio is only 55 percent with 45 percent wasted reads: anonymous memory prefetching is nearly half wasted work making readahead heuristics the problem not readahead itself — measurement — https://lpc.events/event/20/contributions/2421/attachments/2116/4689/Better%20Anon%20(Swap)%20Readahead%20(2).pdf

- Grade: A (kernel practitioner measurement)
- Bucket: linux-memory. The swap readahead waste quantified: nearly half of anonymous prefetching is wasted because access patterns dont match heuristics making readahead a heuristic-quality problem — prefetch waste is heuristic failure. Readahead quality is pattern-matching quality. Bad heuristics are the cost.
