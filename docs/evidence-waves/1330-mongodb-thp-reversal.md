# Wave: entry 1330 (2026-12-24)

## 1330. mongodb officially reverses its thp guidance at version 8: upgraded tcmalloc now performs better with thp enabled — vendor documentation — https://www.mongodb.com/docs/manual/tutorial/disable-transparent-huge-pages/
- Grade: A (vendor-official versioned guidance)
- Bucket: thp. Vendor-official proof that THP guidance is version-dependent: MongoDB told users to disable THP for years, then reversed at 8.0 because its upgraded TCMalloc performs better with THP enabled. The application allocator mediates the THP interaction — vendor guidance expires, and universal rules age badly.
