# Wave: entry 5874 (2026-12-26)

## 5874. production kernel patch packing gpu page tables sixteen per page recovers 1.78 to 1.86 gib per node versus stock 4k kernels validated across a four node cluster with no performance regression demonstrating the 64k kernel memory tax is fixable but requires driver patching — production cluster validation — https://github.com/christopherowen/dgx-spark-memory-saver

- Grade: B+ (production cluster validation)
- Bucket: gb10-evidence. Page table waste fixable but patch required: 1.8gib per node recoverable through nvidia uvm patching validating the magnitude while keeping the fix out of scope for a userland utility — kernel tax quantified with solution boundary.
