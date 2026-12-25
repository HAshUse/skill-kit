---
name: reliable
description: Reliability and observability. Use when the user selects "reliable" or asks for this kind of improvement.
---

# Reliability and observability

1. Read the project first. Report each item below as done, missing or not needed (with the reason).
2. Show a short plan and wait for the user's approval.
3. Implement one item at a time, reusing what the project already has. Test after each.
4. Never delete data, deploy, or change paid infrastructure without asking.
5. End with what changed, what was skipped and any manual steps.

## Checklist
1. Automated backups: schedule, encrypt, store off the main server, set retention, test a restore.
2. Structured logging: JSON with request ID and level; never log secrets or passwords.
3. OpenTelemetry tracing: instrument HTTP and database calls; export via OTLP.
4. API timeouts: set them on every outgoing request and database query.
5. Integration tests for critical flows, using a test database.
6. Automated rollbacks: redeploy the last good version when health checks fail.
7. Monitor p95 API latency per route and alert on a threshold.
