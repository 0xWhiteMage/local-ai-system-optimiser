# Wave: entry 3937 (2026-12-26)

## 3937. gpu power caps engage only when large batches run long generations because decode normally draws less than half the power rating: caps are a no-op for the dominant serving phase — measurement — https://arxiv.org/html/2605.11999

- Grade: A- (controlled measurement)
- Bucket: serving. The power-cap illusion consolidated: decode idles between kernel launches waiting on memory so power draw stays far below any cap — energy policy for decode must target clock frequency not power limits. Cap-based energy management is ineffective where it matters most. Validates clock-ceiling-over-power-cap ordering.
