# Wave: entry 2869 (2026-12-26)

## 2869. optimal readahead window size is application-specific: prediction method finds per-application optima worth up to 59 percent startup improvement — the default is wrong for most applications by differing amounts — kernel measurement — https://www.kernel.org/doc/ols/2010/ols2010-pages-83-90.pdf

- Grade: B+ (kernel measurement)
- Bucket: storage-io. Application-specificity quantified for readahead: the optimal window varies enough per application that a monitoring-driven prediction method beats any static default — exactly the no-universal-configuration shape at the io layer. Model loading is a near-pure sequential case where larger readahead wins; the general-purpose default cannot know that.
