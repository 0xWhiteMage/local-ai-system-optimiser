# Wave: entry 3626 (2026-12-26)

## 3626. multi-document qa performance with 20-30 documents drops below closed-book performance with no documents at all: additional context can be actively harmful not just wasted — measurement — https://direct.mit.edu/tacl/article/doi/10.1162/tacl_a_00638/119630/Lost-in-the-Middle-How-Language-Models-Use-Long

- Grade: A (peer-reviewed measurement)
- Bucket: kv-cache. The context-harm inversion documented: more input can produce worse output than none — context is not monotonically beneficial. The u-shaped attention curve means information placement determines whether context helps or hurts. Serving long contexts costs memory and latency while potentially degrading quality: the triple negative.
