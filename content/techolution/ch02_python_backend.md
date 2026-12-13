# Python and Backend Engineering

## Mental model

Python is a productive language for APIs, data processing, and AI integration. A strong backend answer should include request validation, dependency boundaries, error handling, persistence, concurrency, and observability.

## Core Python concepts

### Functions and object model

Functions are objects. Arguments are passed by object reference, and mutable objects can be changed by a called function. Avoid mutable default arguments:

```python
def append_item(item, items=None):
    items = [] if items is None else items
    items.append(item)
    return items
```

### Dataclasses and type hints

Use dataclasses for structured domain data, but keep validation at the boundary:

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class CreateOrder:
    customer_id: str
    amount_cents: int
```

### Exceptions

Create domain-specific exceptions and translate them to API responses at the edge. Do not catch broad exceptions unless you log and re-raise or intentionally handle the failure.

### Generators

Use generators for lazy iteration and memory-efficient processing:

```python
def read_batches(rows, size):
    for start in range(0, len(rows), size):
        yield rows[start:start + size]
```

## Backend architecture

A common request flow is:

```text
HTTP request
  -> authentication
  -> validation
  -> application service
  -> repository or external client
  -> transaction
  -> response/error mapping
```

Keep controllers thin. Put business rules in services or domain objects. Put database details behind repositories.

## FastAPI patterns

- Use Pydantic models for request and response schemas.
- Use dependency injection for database sessions, auth, and external clients.
- Keep blocking work out of the async event loop.
- Return stable error shapes.
- Use lifespan hooks for startup and shutdown resources.

## Async versus sync

Use async for high-concurrency I/O. Use sync or process pools for CPU-heavy work. An async endpoint that performs a blocking database call or CPU loop stops other requests from making progress.

## Practice

1. Implement an endpoint that validates a request, calls a service, and maps domain errors.
2. Add a repository interface and an in-memory test implementation.
3. Write tests for success, validation failure, dependency failure, and timeout.
4. Explain the difference between a coroutine, task, and future.
5. Profile a slow endpoint and identify one CPU or I/O bottleneck.

## Self-check

- Can you explain the GIL without claiming it prevents every form of concurrency?
- Can you explain why a `try/except` around a whole request is usually too broad?
- Can you justify when to use async, threads, or processes?
