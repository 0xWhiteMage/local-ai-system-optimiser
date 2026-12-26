# Wave: entry 3728 (2026-12-26)

## 3728. production output lengths fit exponential distributions meaning remaining length is memoryless and unconditioned on progress: output length is fundamentally unpredictable mid-generation — measurement — https://nllqi2fkfy-prod.usenix.org/system/files/nsdi26-xiang-servegen.pdf

- Grade: A+ (production trace analysis)
- Bucket: serving. The output-length memorylessness documented in production: exponential distributions mean knowing 100 tokens are generated tells nothing about how many remain — length prediction cannot improve mid-generation because the information does not exist. Heavy tails with p99/p50 ratio 10.77 confirm variance is intrinsic. Scheduling on predicted length is structurally unsound.
