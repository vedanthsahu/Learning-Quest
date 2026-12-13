# Cloud, Containers, CI/CD, and DevOps

## Deployment mental model

A deployable system has:

```text
source -> build -> test -> artifact -> environment -> release -> observe
```

Every stage should produce evidence and fail fast.

## Containers

Use a container to package a reproducible runtime. Keep images:

- small
- immutable
- non-root where possible
- pinned to a digest or version
- free of secrets
- scanned for vulnerabilities

Use health checks and graceful shutdown.

## CI/CD

A pipeline should:

1. install locked dependencies
2. run lint and unit tests
3. build the artifact
4. run integration tests
5. scan secrets and dependencies
6. deploy to a staging environment
7. run smoke tests
8. release progressively
9. monitor and roll back

## Cloud architecture

Choose managed services only when their operational benefit exceeds their lock-in and cost. A typical web system may use:

- a CDN and load balancer
- container service or serverless compute
- managed database
- object storage
- queue
- secrets manager
- centralized logging and metrics

## Reliability

- Deploy across availability zones.
- Keep stateless compute horizontally scalable.
- Replicate durable state.
- Use backups and restore tests.
- Use blue/green or canary releases.
- Keep rollback automated.
- Use infrastructure as code.

## Cost

Track:

- compute utilization
- database capacity
- storage growth
- transfer
- logs and traces
- model/API usage

Cost control is architecture: caching, batching, retention, and right-sizing all matter.

## Practice

1. Draw a deployment pipeline for a Python API.
2. Explain what would be in the artifact.
3. Define a rollback trigger.
4. Design a backup and restore test.
5. Compare containers with serverless for a bursty workload.

## Interview question

"How would you deploy this safely?" Your answer should include build reproducibility, environment separation, release strategy, observability, rollback, and ownership.
