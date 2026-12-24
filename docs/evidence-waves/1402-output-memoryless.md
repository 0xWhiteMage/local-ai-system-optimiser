# Wave: entry 1402 (2026-12-24)

## 1402. output lengths are memoryless exponential while inputs are pareto-lognormal; the input-output correlation is weaker than believed — production workload characterization — https://www.usenix.org/system/files/nsdi26-xiang-servegen.pdf
- Grade: A (peer-reviewed production trace analysis)
- Bucket: workload. Production length distributions characterized: input lengths follow Pareto/Log-normal mixtures with fat tails, but output lengths are remarkably Exponential — meaning remaining output length is memoryless, independent of tokens generated so far. The memoryless property invalidates scheduling heuristics that predict remaining work from progress. Input-output correlation exists but is weaker than prior studies claimed.
