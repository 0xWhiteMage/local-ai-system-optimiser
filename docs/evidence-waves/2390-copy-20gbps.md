# Wave: entry 2390 (2026-12-25)

## 2390. gb10 cuda copy bandwidth only about 20.7 gb/s each direction: host-device copies are slow despite unified memory — measured — https://sc26.supercomputing.org/proceedings/posters/poster_files/rpost172s2-file2.pdf
- Grade: A- (measurement)
- Bucket: gb10-memory. The copy-path reality on unified memory: explicit copies don't leverage the shared memory architecture — they traverse a slow path far below memory bandwidth. Reinforces the offload-transfer-costs evidence: copies are expensive even without a pcie bus. Zero-copy access patterns matter on gb10 exactly because its copy path is slow.
