# Wave: entry 5888 (2026-12-26)

## 5888. llama cpp maintainer analysis finds mmap and no mmap exercise entirely different io paths with non mmap staging through pinned buffers with asynchronous upload making performance differences about io path not paging alone requiring decomposed benchmarking — maintainer technical analysis — https://github.com/ggml-org/llama.cpp/discussions/29347

- Grade: A- (maintainer technical analysis)
- Bucket: measurement-evidence. Mmap comparison confound identified: the two paths differ in io staging not just paging making naive mmap ab comparisons measure the wrong thing — measurement methodology nuance for the mmap evidence cluster.
