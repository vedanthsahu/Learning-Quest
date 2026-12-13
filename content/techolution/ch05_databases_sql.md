# Databases, SQL, and Data Modeling

## Start with the data contract

Before choosing a database, identify:

- access patterns
- consistency requirements
- expected write/read volume
- relationships
- retention and deletion policy
- query latency
- failure and recovery requirements

## Relational modeling

Normalize to remove update anomalies, then denormalize only when a measured access pattern requires it.

Example:

```sql
CREATE TABLE customers (
  id UUID PRIMARY KEY,
  email TEXT NOT NULL UNIQUE
);

CREATE TABLE orders (
  id UUID PRIMARY KEY,
  customer_id UUID NOT NULL REFERENCES customers(id),
  status TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_orders_customer_created
ON orders(customer_id, created_at DESC);
```

## Transactions

A transaction groups changes under an all-or-nothing boundary. Isolation levels trade concurrency for anomalies:

- Read committed: common default.
- Repeatable read: stable snapshot for the transaction.
- Serializable: strongest correctness, more conflicts.

Use optimistic locking or a database constraint for concurrent updates that must not lose changes.

## Indexes

An index speeds reads but costs write time and storage. The best index follows the query shape:

```sql
SELECT *
FROM orders
WHERE customer_id = $1
ORDER BY created_at DESC
LIMIT 20;
```

The composite index above supports filtering and ordering. A low-cardinality column alone is often not enough.

## Query planning

Use `EXPLAIN ANALYZE`, then examine:

- sequential scans
- join order
- estimated versus actual rows
- index usage
- sort and temporary table cost
- lock waits

Do not add indexes only because a query is slow. Confirm the bottleneck.

## NoSQL selection

Use a document store when the document is the natural unit and relationships are limited. Use a key-value store for low-latency lookup and TTL. Use a wide-column store for high-volume partitioned writes. Use a graph database when traversing relationships is the core workload.

## Practice

1. Model users, teams, projects, tasks, comments, and audit events.
2. Write queries for the latest 20 tasks per project.
3. Explain how to prevent duplicate order creation.
4. Add indexes and justify each one.
5. Compare PostgreSQL with DynamoDB for one access pattern.

## Self-check

- Can you explain ACID and isolation levels without memorized definitions?
- Can you identify a missing index from query shape?
- Can you explain when denormalization is a deliberate trade-off?
