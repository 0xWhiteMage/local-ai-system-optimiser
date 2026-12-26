# Wave: entry 3812 (2026-12-26)

## 3812. direct reclaim synchronously flushes up to 1024 dirty pages before allocation can proceed while 31 percent of all evicted pages are re-faulted later: memory reclaim creates its own future demand — measurement — https://rausavar.github.io/pubs/liang_atc20.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The direct-reclaim cost chain documented: allocations stall on synchronous dirty writeback and evictions are wasted work a third of the time because the pages come back — thrashing means reclaim is not just slow but counterproductive. Memory pressure creates a feedback loop of wasted io. Prevention through headroom beats reaction.
