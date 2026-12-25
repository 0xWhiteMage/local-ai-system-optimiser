# Wave: entry 2262 (2026-12-25)

## 2262. kv dropping quality degradation is task-type-dependent: summarization worst, few-shot surprisingly tolerant — benchmark — https://epub.uni-bayreuth.de/id/eprint/9365/1/main.pdf
- Grade: A- (systematic benchmark)
- Bucket: serving-config. The quality cost of kv compression is not uniform: tasks needing global synthesis (summarization) suffer most, tasks with concentrated relevant context tolerate compression. Whether kv compression is acceptable depends on what the user does with the model — yet another workload-dependence axis. Long-context heavy users and short-qa users need different configurations.
