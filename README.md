# Advanced DSA Practice

This repository is my working space for advanced data structures and algorithms practice. The goal is to build the pattern recognition, reasoning, and coding fluency needed for hard technical interviews and for solving unfamiliar problems with confidence.

The aim is not to collect solved problems. It is to understand *why* a technique works, recognize when it applies, and explain my reasoning clearly before writing any code.

---

## Goals

1. **Recognize patterns quickly.** From a problem's wording and constraints, identify the likely technique (monotonic stack, segment tree, max flow, DP over subsets, and so on).
2. **Reason before coding.** State a brute force, find the bottleneck, and improve it step by step, explaining each step in words first.
3. **Write clean, correct Python.** Use clear names, handle edge cases deliberately, and state complexity I can defend.
4. **Handle unfamiliar problems.** Break a new problem into known sub-problems, and reduce it to a pattern I have already mastered.
5. **Build durable memory.** Revisit solved problems on a schedule so techniques stay available under pressure.
6. **Measure honestly.** Track mistakes and their causes, not only what I solved.

---

## Repository Layout

```
.
├── README.md                 # This plan
├── solutions/
│   ├── by-pattern/           # Solutions grouped by technique
│   └── by-source/            # Solutions grouped by platform or contest
├── notes/
│   ├── patterns.md           # One-page summary per pattern: signals, template, pitfalls
│   ├── complexity.md         # Reference table of common bounds and their typical algorithms
│   └── mistakes.md           # Log of errors, the correct idea, and the signal I missed
└── progress.md               # Weekly log: problems, time, reflections
```

Each solution file should include:

- Problem name, source, and difficulty
- The pattern used, and one sentence on why it fits
- Time and space complexity
- The edge case that nearly caught me out, if any

---

## Daily Routine (About 90 to 120 Minutes)

1. **Read and restate.** Put the problem in my own words and confirm the input and output format.
2. **Work the examples by hand.** Write down at least one tricky edge case before coding.
3. **Brute force first.** Write the simplest correct approach and its complexity.
4. **Find the bottleneck.** Decide which pattern or data structure removes it.
5. **Code it in Python.** Work without hints for at least 25 minutes before looking.
6. **Test thoroughly.** Run the examples, the edge case, and two cases I invent, including maximum-size inputs for performance.
7. **Write a short note.** Record the pattern, the reason it fit, and the complexity.

If I am stuck after about 30 minutes, I read a hint, not the full solution, then re-solve from scratch the next day. I do not move on until I can explain the solution aloud without notes.

---

## Core Topics

Work through each topic with roughly 8 to 12 problems, mixing Medium and Hard, and revisit the hardest ones later.

**Arrays and strings**
- Two pointers and fast and slow pointers
- Sliding window (fixed and variable size), including counting windows with constraints
- Prefix sums, difference arrays, and 2D prefix sums
- Monotonic stacks and deques
- String hashing, rolling hash, and Z-function or KMP for pattern matching

**Searching and sorting**
- Binary search on sorted arrays and on the answer
- Custom comparators, sort keys, and stable sorting tricks
- Interval problems: merging, sweeping, and scheduling
- Quickselect and order statistics

**Hashing and counting**
- Frequency maps and complement lookup
- Coordinate compression for large or sparse values
- Hash-based grouping and canonical keys

**Linked lists and stacks**
- In-place reversal, cycle detection, and merging
- Expression evaluation and bracket structures
- Next-greater and next-smaller with monotonic stacks

---

## Advanced Data Structures

**Trees**
- Traversals (recursive and iterative) and Euler tour techniques
- Binary search trees: validation, range queries, order statistics
- Lowest common ancestor with binary lifting
- Tree DP: values computed bottom-up, including rerooting
- Tries, including bitwise tries for XOR queries

**Heaps and priority queues**
- Top-k selection and running medians with two heaps
- Lazy deletion patterns
- Scheduling and greedy merging

**Range queries**
- Segment trees: point updates and range queries, lazy propagation
- Fenwick trees (BIT) for prefix sums and inversion counting
- Sparse tables for static range minimum or maximum
- Sqrt decomposition, when it is the simplest correct option

**Union-find**
- Path compression and union by rank or size
- Offline connectivity queries and parity-based union-find

---

## Graph Algorithms

- BFS for unweighted shortest paths, and multi-source BFS
- DFS for connectivity, cycles, articulation points, and bridges
- Topological sort (Kahn's algorithm and DFS-based)
- Dijkstra's algorithm and 0-1 BFS
- Bellman-Ford and negative-cycle detection
- Floyd-Warshall for all-pairs shortest paths on small graphs
- Minimum spanning trees: Kruskal and Prim
- Strongly connected components (Tarjan or Kosaraju)
- Bipartite checking and two-coloring
- Network flow basics: max flow with Edmonds-Karp or Dinic, and min cut reasoning

---

## Dynamic Programming

- One-dimensional DP: linear recurrences and state reduction
- Two-dimensional DP: grids, string alignment, and edit distance
- Knapsack variants: 0/1, unbounded, and bounded
- Interval DP and matrix-chain-style splitting
- Bitmask DP over small sets, including traveling salesman on small graphs
- DP on trees and DAGs
- Digit DP for counting numbers under constraints
- Optimizing DP with monotonic queues or convex hull trick, when the structure allows it

---

## Greedy and Other Techniques

**Greedy**
- Interval scheduling and activity selection
- Exchange arguments: proving that a greedy choice is safe
- Huffman-style merging with a heap

**Backtracking**
- Permutations, combinations, and subsets with pruning
- Constraint problems: N-Queens, Sudoku-style search
- Meet-in-the-middle for exponential search spaces

**Bit manipulation**
- XOR properties and set-membership tricks
- Masks, subset enumeration, and counting set bits
- Gray code and bit-parallel techniques

**Math and number theory**
- GCD and LCM, extended Euclid
- Sieve of Eratosthenes and prime factorization
- Modular arithmetic, modular inverse, and fast exponentiation
- Combinatorics with precomputed factorials and Pascal's triangle

---

## Mixed Practice and Mock Sessions

Real interviews do not announce the pattern, so a large share of practice should be unlabeled.

- **Mixed sets:** 3 to 4 problems of unknown type per session, timed at 30 to 40 minutes each.
- **Mock sessions:** one 45-minute session a week, explaining my approach aloud while coding.
- **Review day:** once a week, no new problems. I revisit the mistakes log and re-solve three older problems from scratch.
- **Contests:** occasional timed contests on a judge platform, to practice under pressure.

---

## Review Schedule

Techniques fade without repetition, so each solved problem returns to the rotation:

| Revisit after | Action |
|---------------|--------|
| 1 day | Re-solve from memory, without notes |
| 3 days | Re-solve and time it |
| 7 days | Explain the solution aloud, then code it |
| 21 days | Solve a variant with a changed constraint |

Any problem I failed on the first attempt goes into `notes/mistakes.md` with three lines: what went wrong, the correct idea, and the signal that should have pointed to it.

---

## Measuring Progress

Each week I record in `progress.md`:

- Problems solved from scratch (not after reading a solution)
- Average time per Hard and per Medium problem
- Number of problems that needed a hint
- The pattern I struggled with most
- One idea I now explain better than before

A problem counts as *learned* only when I can solve it again a week later without notes.

---

## Problem Sources

- **LeetCode:** filter by tag and difficulty, for breadth and interview-style phrasing
- **Codeforces:** Div 2 problems, for reasoning under tight constraints
- **AtCoder:** ABC and ARC problems, for clear statements and strong math
- **NeetCode and similar roadmaps:** as a cross-check on coverage
- **Textbooks and lecture notes:** for proofs and theory behind each technique

---

## Language and Tools

- **Language:** Python 3, with type hints on every signature
- **Testing:** a small test file per topic, with example cases, edge cases, and a random stress test against a brute force where practical
- **Complexity:** big-O for time and space above each solution
- **Style:** clear names, no clever one-liners that hide the logic

---

## Principles

- **Understand before optimizing.** A correct brute force is the foundation for every improvement.
- **Name the pattern.** Being able to justify "this is a segment tree problem because..." matters more than the code.
- **Edge cases decide correctness.** Empty inputs, single elements, duplicates, negatives, and maximum sizes come first.
- **Consistency beats intensity.** Steady daily work outlasts occasional marathons.
- **Record the failures.** A logged mistake teaches more than a logged success.

---

## Milestones

- **Month 1:** Solve Medium problems on arrays, strings, and hashing within 30 minutes, with a clear explanation of each pattern.
- **Month 2:** Work through trees, heaps, and graphs, including Dijkstra and topological sort, from a blank page.
- **Month 3:** Handle segment trees, DP, and union-find on Medium and Hard problems, and state the complexity of each approach.
- **Ongoing:** Run timed mixed sets and mock sessions, keep the review schedule, and add one new pattern to the notes each week.
