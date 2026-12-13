# Agents, Tool Use, and MCP

## Agent loop

A useful agent loop has:

```text
observe -> reason -> choose tool -> execute -> validate -> continue or stop
```

The loop should have a maximum step count, timeout, budget, and explicit completion criteria.

## Agents versus workflows

Use a deterministic workflow when the steps are known. Use an agent when the system must choose actions based on changing context. Agents are harder to test and more expensive, so use them only where flexibility creates value.

## Tool contracts

Every tool should have:

- a narrow purpose
- typed inputs and outputs
- authorization checks
- timeout and retry policy
- audit logging
- side-effect classification
- a safe failure response

Never give an agent a broad "execute command" tool when a narrower operation will do.

## MCP

Model Context Protocol standardizes how models discover and call tools and resources. A strong MCP design:

- exposes least-privilege tools
- validates all arguments
- separates read and write operations
- avoids secret exposure
- logs tool calls without sensitive payloads
- treats tool output as untrusted data

## Human approval

Require approval for irreversible or high-impact actions:

- deleting data
- changing production configuration
- sending external communication
- spending money
- modifying authorization

The approval should show the exact action and its consequence.

## Agent failure modes

| Failure | Guardrail |
|---|---|
| Endless loop | step, time, and cost limit |
| Wrong tool | constrained tool schema and policy check |
| Prompt injection | separate untrusted content and validate tool calls |
| Hallucinated state | verify state from authoritative systems |
| Partial failure | idempotency and resumable checkpoints |
| Secret leakage | scoped credentials and output filtering |

## Practice

1. Design an agent that triages support incidents.
2. Define its tools and permissions.
3. Add a human approval step.
4. Explain how to resume after a tool timeout.
5. Write three adversarial tests for prompt injection.

## Interview answer

Explain not only how the agent works, but why it should be allowed to take each action and how a failure is contained.
