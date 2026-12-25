---
name: secure
description: Security hardening. Use when the user selects "secure" or asks for this kind of improvement.
---

# Security hardening

1. Read the project first. Report each item below as done, missing or not needed (with the reason).
2. Show a short plan and wait for the user's approval.
3. Implement one item at a time, reusing what the project already has. Test after each.
4. Never delete data, deploy, or change paid infrastructure without asking.
5. End with what changed, what was skipped and any manual steps.

## Checklist
1. Hash passwords with Argon2id via a maintained library; rehash old hashes at next login.
2. Keep API keys on the server, in environment variables; flag keys already exposed so they can be rotated.
3. Implement RBAC, checked on the server for every protected action; deny by default.
4. Prevent SQL injection with parameterised queries; allow-list dynamic column names.
5. Add rate limiting, stricter on login and password reset; use a shared store if there are several servers.
6. Configure cookies with HttpOnly, Secure and SameSite; add CSRF protection where needed.
