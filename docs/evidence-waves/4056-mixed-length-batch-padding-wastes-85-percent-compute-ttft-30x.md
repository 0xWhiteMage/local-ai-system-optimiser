# Wave: entry 4056 (2026-12-26)

## 4056. mixed-length batching wastes 84.8-87.4 percent of compute through padding and imposes 29-31x ttft penalty on short requests: length heterogeneity is catastrophic for batched prefill — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/bbb7506579431a85861a05fff048d3e1-Paper-Conference.pdf

- Grade: A (mlsys peer-reviewed measurement)
- Bucket: serving. The padding waste quantified: batching heterogeneous lengths together destroys most of the compute value making length-aware scheduling essential not optional — batch composition is a compute efficiency variable. Padding is the hidden batching tax. Length mixing is waste manufacturing.
