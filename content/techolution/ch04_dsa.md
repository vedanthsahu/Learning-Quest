# Data Structures, Algorithms, and Problem Solving

## The interview loop

1. Restate the problem and confirm constraints.
2. Ask for input ranges and edge cases.
3. Give a brute-force solution.
4. Improve it with the right data structure or pattern.
5. State time and space complexity.
6. Write clean code.
7. Test normal, empty, duplicate, and boundary cases.

## Pattern recognition

| Signal | Likely pattern |
|---|---|
| Contiguous subarray or substring | Sliding window |
| Sorted array and target | Binary search |
| Pair/triple from array | Two pointers or hash map |
| Hierarchical relationships | DFS/BFS |
| Shortest path with weighted edges | Dijkstra |
| Min/max with repeated choices | Heap |
| Repeated prefixes | Trie |
| Frequent lookups and unique values | Hash map/set |
| Ordering dependencies | Topological sort |

## Complexity

Do not stop at a Big-O label. Explain:

- average versus worst case
- memory allocated by the algorithm
- recursion stack
- data movement and I/O
- whether the input is already sorted

## Data structure trade-offs

| Structure | Fast | Slow | Useful for |
|---|---|---|---|
| Array | indexed access | insertion/removal | ordered contiguous data |
| Hash map | average lookup | worst-case collision | key/value lookup |
| Stack | LIFO operations | arbitrary access | undo, parsing, DFS |
| Queue | FIFO operations | arbitrary access | scheduling, BFS |
| Heap | min/max extraction | search | priority queues |
| Tree | ordered traversal | balancing complexity | hierarchical search |
| Graph | relationships | representation-dependent | networks and dependencies |

## Practice set

1. Longest substring without repeated characters.
2. Two-sum using a hash map.
3. Merge two sorted lists.
4. Valid parentheses.
5. Binary search with a first-occurrence edge case.
6. Level-order traversal of a tree.
7. Detect a cycle in a directed graph.
8. Top-K frequent elements using a heap.

## Code quality

- Name variables for meaning, not type.
- Avoid unnecessary mutation.
- Keep helpers small.
- Do not hide a second pass inside a "single-pass" explanation.
- Test with adversarial inputs.

## Self-check

Can you solve a problem from a blank page, explain the invariant, and prove the complexity without reading your code?
