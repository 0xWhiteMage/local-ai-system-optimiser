# Wave: entry 2954 (2026-12-26)

## 2954. tool-initiated steps outnumber user-initiated seven to one in agent traces and drive most context growth: the agent loop not the user is the load generator — production measurement — https://tracelab.cs.washington.edu/paper.pdf

- Grade: A- (peer-reviewed production traces)
- Bucket: serving. Agent serving load is machine-generated: the user's single instruction fans out into dozens of model invocations with compounding context. Arrival-rate capacity models built on human typing speed underestimate agentic load by an order of magnitude. Serving capacity planning must count steps, not users.
