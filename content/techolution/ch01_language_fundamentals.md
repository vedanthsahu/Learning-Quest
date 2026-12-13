# JavaScript, TypeScript, and Language Fundamentals

## Why this matters

Most technical interviews test the way you reason, not whether you memorized syntax. JavaScript and TypeScript questions commonly expose gaps in scope, asynchronous behavior, data structures, and type design.

## Core JavaScript concepts

### Values and references

Primitive values are copied by value. Objects, arrays, maps, and functions are copied by reference. This difference explains aliasing bugs:

```javascript
const original = { count: 1 };
const alias = original;
alias.count = 2;
console.log(original.count); // 2
```

Use immutable updates when a function must not mutate caller-owned state:

```javascript
function increment(item) {
  return { ...item, count: item.count + 1 };
}
```

### Scope and closures

A closure retains access to variables from its lexical scope. It is useful for factories and private state, but can retain memory longer than expected.

```javascript
function createCounter() {
  let count = 0;
  return () => ++count;
}
```

### Prototypes and classes

Classes are a readable syntax over prototype-based behavior. Prefer composition when objects need small, independently replaceable capabilities.

### Equality and truthiness

Use strict equality (`===`) unless coercion is deliberately required. Avoid relying on truthiness for values such as `0`, `""`, or `null`.

## TypeScript patterns

Use types to make invalid states difficult:

```typescript
type Result<T> =
  | { ok: true; value: T }
  | { ok: false; error: string };

function requireUser(user: User | null): Result<User> {
  if (!user) return { ok: false, error: "User not found" };
  return { ok: true, value: user };
}
```

Prefer narrow interfaces at module boundaries. Avoid `any`; use `unknown` and runtime validation when data enters from an external source.

## Interview-quality answers

When asked a language question:

1. State the behavior.
2. Show a minimal example.
3. Explain the consequence.
4. Mention the trade-off or edge case.

## Practice

1. Implement `groupBy(items, key)` without using a library.
2. Implement a retry helper that accepts a delay function and abort signal.
3. Explain why `map`, `filter`, and `reduce` may or may not be preferable to a loop.
4. Convert a JavaScript module to TypeScript and eliminate every `any`.
5. Find one closure that could retain too much state and explain how to fix it.

## Self-check

- Can you explain pass-by-reference without saying "objects are passed by reference"?
- Can you distinguish a type assertion from runtime validation?
- Can you explain event-loop scheduling in one minute?
