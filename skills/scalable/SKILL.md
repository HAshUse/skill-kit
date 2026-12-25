---
name: scalable
description: Scaling. Use when the user selects "scalable" or asks for this kind of improvement.
---

# Scaling

1. Read the project first. Report each item below as done, missing or not needed (with the reason).
2. Show a short plan and wait for the user's approval.
3. Implement one item at a time, reusing what the project already has. Test after each.
4. Never delete data, deploy, or change paid infrastructure without asking.
5. End with what changed, what was skipped and any manual steps.

## Checklist
1. Horizontal scaling: make the app safe to run as several instances.
2. Move heavy work to a job queue with retries, backoff and a dead-letter queue.
3. Keep servers stateless: sessions and uploads go to shared storage.
4. Add load balancing with health checks.
5. Add circuit breakers around external services, with timeouts and a fallback.
6. Use idempotency keys on payments and other non-repeatable requests; store key and result.
