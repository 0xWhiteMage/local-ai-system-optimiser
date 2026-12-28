# Wave: entry 9973 (2026-12-26)

## 9973. Pre-training control audit of six public mammography datasets using controls that see only non-diagnostic information: in KAU-BCMD image GEOMETRY alone predicted the BI-RADS diagnostic class at AUC 1.0000 in a local copy and 0.979 mean in the public archive, with texture alone at 0.847 after resizing; in CMMD a sub-collection filename prefix predicted malignancy at 0.775 and an identifier-order control hit 0.9926. Datasets whose diagnostic label is recoverable from non-diagnostic artifacts yield high, reproducible, and completely UNINFORMATIVE model performance — published results on leaked benchmarks measure artifact exploitation, and the leakage is dataset-structural so no amount of careful splitting fixes it. Benchmark auditing with non-diagnostic controls should be a precondition for any medical-imaging result: the artifacts are invisible to standard train-test hygiene because they ride along inside legitimate examples. https://arxiv.org/abs/2611.32899

- Grade: A
- Bucket: measurement-validity
