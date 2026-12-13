# Security, Testing, and Observability

## Security by design

Security controls belong in architecture, not as a final checklist:

- authenticate every user or service
- authorize every resource action
- validate all input
- enforce least privilege
- encrypt in transit and at rest
- rotate secrets
- log security-relevant events
- isolate tenant data

## Common risks

| Risk | Preventive control |
|---|---|
| Injection | parameterized queries and strict schemas |
| Broken authorization | resource-level checks, not only route checks |
| Secrets in code | secret manager and scanning |
| SSRF | URL allowlists and network isolation |
| Prompt injection | untrusted-data boundaries and tool policy |
| Excessive permissions | least privilege and short-lived credentials |
| Unsafe uploads | type/content validation, isolated storage |

## Testing pyramid

Use many fast unit tests, focused integration tests, and a small number of end-to-end tests.

Test:

- happy path
- validation
- authorization
- timeout
- partial failure
- retries and duplicate requests
- concurrency
- data migration

## Observability

The three pillars are logs, metrics, and traces. A useful production signal includes:

- request or trace ID
- operation name
- duration
- status/error category
- tenant or service identity without sensitive values
- dependency latency

Avoid logging secrets, tokens, passwords, or personal data.

## Alerting

Alert on user-visible symptoms and error budgets, not only CPU. Every alert should have:

- a clear symptom
- a runbook
- an owner
- a threshold and duration
- a suppression or escalation policy

## Production readiness checklist

- [ ] Authentication and authorization tested
- [ ] Backups and restore tested
- [ ] Timeouts and retries bounded
- [ ] Secrets rotated
- [ ] Errors classified
- [ ] Logs redact sensitive values
- [ ] Metrics and dashboards exist
- [ ] Alerts have runbooks
- [ ] Rollback is rehearsed
- [ ] Load and failure tests completed

## Practice

1. Threat-model a file-upload service.
2. Write tests for vertical privilege escalation.
3. Add a trace to a request that calls two dependencies.
4. Define three alerts and their runbooks.
5. Explain how to test a retry that can duplicate a side effect.
