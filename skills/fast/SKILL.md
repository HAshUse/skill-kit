---
name: fast
description: Performance upgrades. Use when the user selects "fast" or asks for this kind of improvement.
---

# Performance upgrades

1. Read the project first. Report each item below as done, missing or not needed (with the reason).
2. Show a short plan and wait for the user's approval.
3. Implement one item at a time, reusing what the project already has. Test after each.
4. Never delete data, deploy, or change paid infrastructure without asking.
5. End with what changed, what was skipped and any manual steps.

## Checklist
1. Add Redis caching: cache slow, frequently read data; set a TTL and invalidate on writes.
2. Debounce the search box: about 300 ms; cancel stale requests.
3. Lazy-load images: loading="lazy" below the fold only.
4. Convert photos to WebP: keep originals; set width and height.
5. Paginate API results: enforce a maximum page size; prefer cursors for large tables.
6. Fix N+1 queries: find queries inside loops; use joins or eager loading.
7. Enable Brotli: at the proxy/CDN if there is one, else in the server.
