# Wave: entry 2908 (2026-12-26)

## 2908. ksm plus thp zero-page interaction causes unintended behavior: splitting one page frees entire 2mb thp bypassing rate limiting — 1gb freed almost instantly — kernel mechanism interactions — https://patchew.org/linux/20260508170509.640851-1-npache@redhat.com/

- Grade: A- (kernel patch documentation)
- Bucket: linux-memory. The interaction-bug class documented: two memory mechanisms each correct in isolation produce a compounding misbehavior — ksm rate limiting defeated by thp split side effects. Memory-management features interact in ways their individual designs never anticipated. Validates the conservative posture: the more memory mechanisms active simultaneously, the more undocumented interactions exist.
