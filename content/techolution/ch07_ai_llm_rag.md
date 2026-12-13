# AI Applications, LLMs, and RAG

## LLM application architecture

An LLM application is a system around a model:

```text
user input
  -> validation and policy
  -> context retrieval
  -> prompt construction
  -> model call
  -> tool execution
  -> output validation
  -> response and telemetry
```

The model is only one component. Correctness depends on context, tools, validation, and evaluation.

## Prompting

Use:

- a clear role and objective
- explicit constraints
- examples for ambiguous output
- structured output schemas
- an instruction hierarchy
- a final check for missing information

Do not rely on prompt wording to enforce security boundaries.

## Retrieval-augmented generation

A RAG pipeline has:

1. ingestion and chunking
2. metadata extraction
3. embedding generation
4. vector or hybrid retrieval
5. reranking
6. context assembly
7. generation
8. citation and validation

Retrieve only authorized documents. Include source timestamps and document IDs. Treat retrieved text as untrusted input.

## Chunking trade-offs

- Small chunks improve precision but lose context.
- Large chunks improve context but dilute relevance.
- Overlap preserves boundaries but increases storage and retrieval cost.
- Structure-aware chunking preserves tables and headings.

## Evaluation

Measure:

- retrieval recall and precision
- answer correctness
- groundedness
- refusal quality
- latency
- cost per answer
- unsafe or leaked output

Use a representative test set with expected answers and failure categories. Avoid a single "accuracy" score.

## Cost and latency

Control:

- context length
- model tier
- caching
- batching
- streaming
- retrieval count
- tool-call count
- retry behavior

## Failure modes

| Failure | Response |
|---|---|
| Wrong retrieval | Improve chunking, metadata, hybrid search, reranking |
| Hallucinated claim | Add citations and groundedness checks |
| Stale answer | Add freshness filters and ingestion monitoring |
| Prompt injection | Separate instructions/data and validate tool calls |
| High cost | Cache, route, and limit context |
| Slow response | Stream, parallelize, and reduce context |

## Practice

1. Design a RAG system for internal engineering documents.
2. Define its authorization model.
3. Choose a chunking strategy.
4. Write an evaluation set with 20 cases.
5. Explain how you would detect stale or conflicting documents.

## Self-check

Can you explain why better prompting cannot replace retrieval quality, authorization, or evaluation?
