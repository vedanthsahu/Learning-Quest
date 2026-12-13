# Mock Interview, Final Revision, and Readiness

## Mock interview format

Use a 75-minute session:

| Time | Segment |
|---|---|
| 0-10 min | Introduction and project walkthrough |
| 10-30 min | Coding problem |
| 30-50 min | Backend or system design |
| 50-65 min | AI/cloud/security scenario |
| 65-75 min | Behavioral questions and feedback |

## Coding prompt

Build a rate limiter that:

- accepts a user key and request time
- allows a fixed number of requests per minute
- rejects excess requests
- is thread-safe
- can be tested without sleeping
- explains memory growth and cleanup

Do not start with code. Confirm requirements and state the data structure.

## System-design prompt

Design a document-analysis service that:

- accepts PDFs and images
- extracts text and tables
- supports asynchronous jobs
- preserves tenant isolation
- reports progress
- handles retries and failed documents
- exposes results through an API

Include storage, queue, workers, status, security, observability, and cost.

## AI prompt

Design an internal knowledge assistant:

- answers from approved documents
- cites sources
- blocks unauthorized documents
- detects stale content
- evaluates answer quality
- limits cost

Explain retrieval, prompt injection defense, evaluation, and human escalation.

## Evaluation rubric

| Dimension | 0 | 1 | 2 |
|---|---|---|---|
| Clarification | Jumps to solution | Some questions | Requirements and constraints clear |
| Technical depth | Surface-level | Correct patterns | Trade-offs and failure modes |
| Communication | Unstructured | Understandable | Concise and adaptive |
| Code quality | Incorrect or messy | Works | Tested, clear, and robust |
| Ownership | Vague | States role | Decisions and impact clear |

Aim for 2 in every dimension.

## Final revision checklist

- [ ] Explain your strongest project in five minutes.
- [ ] Explain one failure and what you changed.
- [ ] Solve 10 coding problems under time limits.
- [ ] Draw one backend, one system, and one AI architecture.
- [ ] Explain authentication, authorization, and tenant isolation.
- [ ] Explain transactions, indexes, and query plans.
- [ ] Explain retries, idempotency, queues, and dead-letter handling.
- [ ] Explain monitoring, alerting, and incident response.
- [ ] Rehearse 5 behavioral stories.
- [ ] Complete a full mock interview.

## 24 hours before the interview

- Review notes, not entire chapters.
- Sleep and eat normally.
- Prepare your environment and links.
- Keep a short "why this role" answer.
- Stop adding new topics.
