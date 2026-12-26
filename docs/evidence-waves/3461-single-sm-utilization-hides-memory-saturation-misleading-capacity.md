# Wave: entry 3461 (2026-12-26)

## 3461. a single sm utilization percentage can make an inference workload look compute-saturated while hiding memory-bound execution: the standard capacity metric misreads the dominant phase — measurement — https://arxiv.org/abs/2609.12923

- Grade: A- (peer-reviewed measurement)
- Bucket: measurement. The utilization metric failure documented at hardware level: sm busy-ness and dram saturation are different axes — decode scores high on one while starved on the other. Capacity planning from utilization percentages allocates against the wrong resource. Replicates the tensor-pipe counter finding from the utilization side.
