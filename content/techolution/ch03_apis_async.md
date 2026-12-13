# APIs, HTTP, and Asynchronous Systems

## API contract first

A useful API contract defines resources, status codes, request validation, response shapes, authentication, idempotency, pagination, and error behavior.

## REST fundamentals

| Operation | Typical method | Success | Failure |
|---|---|---|---|
| Create | POST | 201 | 400, 409, 422 |
| Read | GET | 200 | 404 |
| Replace | PUT | 200/204 | 404, 422 |
| Update | PATCH | 200/204 | 404, 422 |
| Delete | DELETE | 204 | 404, 409 |

Use nouns for resources. Keep API versions intentional. Do not expose database identifiers or internal error details unnecessarily.

## Idempotency

Retries are safe only when the operation is idempotent. For payments or other side effects, require an idempotency key and store the result of the first accepted request.

```text
Request key K
  -> key seen? return stored response
  -> process operation once
  -> store response with key
  -> return response
```

## Timeouts and retries

Every external call needs:

- connect timeout
- read timeout
- bounded retry count
- backoff with jitter
- a retry policy that excludes non-idempotent operations
- circuit-breaker behavior after repeated failures

## Async patterns

Use queues when work may outlive the request:

```text
API -> enqueue job -> worker -> status/result store
```

For a queued system, define:

- delivery semantics
- retry and dead-letter behavior
- duplicate handling
- ordering requirements
- visibility timeout
- backpressure

## Pagination

Cursor pagination is preferable for large or frequently changing datasets. Offset pagination is simple but becomes slow and inconsistent as the dataset grows.

## Practice

1. Design `POST /orders` with validation, idempotency, and error responses.
2. Draw the request lifecycle from ingress to database and external service.
3. Explain how to retry a failing downstream call safely.
4. Design a job status endpoint for asynchronous processing.
5. Compare REST, GraphQL, SSE, and WebSockets for one product requirement.

## Interview answer template

- State the requirement and assumptions.
- Identify the critical invariants.
- Choose the API shape.
- Explain failure handling.
- Explain scale and observability.
- State what you would revisit.
