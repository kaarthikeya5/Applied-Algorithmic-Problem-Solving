# DSA Practice Plan

This repository is my working space for practicing data structures and algorithms. It starts with the **SET - A Winter** problem set (50 original Easy and Medium problems over 25 days) and then moves on to a broader plan that covers the patterns, data structures, and problem-solving habits I need for technical interviews and for building good instincts in general.

The goal is not to collect solved problems. The goal is to understand *why* a technique works, to recognize when it applies, and to explain my reasoning clearly before I write any code.

---

## Goals

1. **Recognize patterns quickly.** Given a new problem, identify the likely technique (two pointers, sliding window, BFS, DP, and so on) from its constraints and wording.
2. **Reason before coding.** Write down a brute force, find the bottleneck, and then improve it. Explain each step in words first.
3. **Write clean Python.** Use clear names, correct edge-case handling, and complexity notes I can defend.
4. **Build durable memory.** Revisit problems on a schedule so the techniques stay available when I need them.
5. **Measure honestly.** Track what I got wrong and why, not only what I solved.

---

## How This Repo Is Organized

```
.
├── README.md                          # This plan
├── SET - A Winter.pdf                 # 50-problem, 25-day set (statements only)
├── solutions/
│   ├── set-a-winter/                  # Solutions for the 50-problem set, by day
│   └── patterns/                      # Solutions grouped by technique
├── notes/
│   ├── patterns.md                    # One-page summary per pattern
│   └── mistakes.md                    # Log of errors and the lesson from each
└── progress.md                        # Weekly log: problems, time spent, reflections
```

Each solution file should include:

- The problem name and source
- The pattern used and a one-sentence reason it fits
- Time and space complexity
- A short note on the edge case that nearly caught me out

---

## Phase 1: The 25-Day Set (Weeks 1 to 4)

The set is designed as a sequence, so I work through it in order:

| Days | Focus |
|------|-------|
| 1 to 5 | Prefix sums, two pointers, sliding window, hashing |
| 6 to 7 | Binary search on the answer |
| 8 to 12 | Linked lists, stacks, queues, trees, tries |
| 13 to 15 | Graphs: BFS, DFS, union-find, topological order, Dijkstra |
| 16 to 18 | Greedy, dynamic programming |
| 19 to 25 | Mixed review across hashing, prefix sums, trees, graphs, DP, and linked lists |

**Daily routine (about 90 to 120 minutes):**

1. Read the statement and restate it in my own words. Confirm the input and output format.
2. Work out the examples by hand, and write down at least one edge case.
3. Try a brute-force approach and write its complexity.
4. Look for the bottleneck and decide which pattern removes it.
5. Code the solution in Python without looking at hints, unless I have been stuck for 20 minutes.
6. Test against the example, the edge case, and two extra cases I invent.
7. Write a two-line note: the pattern and the reason it fit.

If I cannot solve a problem after roughly 30 minutes, I read the hint, then try again from scratch the next day. I do not move on until I can explain the solution aloud.

---

## Phase 2: Core Topics Beyond the Set (Weeks 5 to 8)

After the set, I broaden the coverage. For each topic I aim for about 8 to 12 problems, mixing Easy, Medium, and a few Hard ones.

**Arrays and strings**
- Two pointers, fast and slow pointers
- Sliding window (fixed and variable size)
- Prefix sums and difference arrays
- Monotonic stacks and deques
- String hashing and rolling hash

**Searching and sorting**
- Binary search on a sorted array
- Binary search on the answer
- Custom comparators and sorting with keys
- Merge intervals and sweep-line techniques

**Hashing**
- Frequency maps and counting
- Pair finding and complement lookup
- Coordinate compression

**Linked lists and stacks**
- Reversal, cycle detection, merging, and in-place edits
- Expression evaluation and bracket matching
- Next-greater and next-smaller problems

---

## Phase 3: Advanced Topics (Weeks 9 to 12)

**Trees**
- Traversals (DFS, BFS, and iterative variants)
- Binary search trees: validation, insertion, and range queries
- Lowest common ancestor
- Tree DP: computing values bottom-up
- Serialization and reconstruction

**Heaps**
- Top-k problems and running medians
- Merging sorted streams
- Scheduling with a priority queue

**Graphs**
- BFS for shortest paths in unweighted graphs
- DFS for connectivity, cycles, and components
- Topological sort (Kahn's algorithm and DFS-based)
- Union-find with path compression and union by rank
- Dijkstra's algorithm and 0-1 BFS
- Minimum spanning trees (Kruskal and Prim)
- Bipartite checking

**Dynamic programming**
- One-dimensional DP: linear recurrences and house-robber patterns
- Two-dimensional DP: grids and string alignment
- Knapsack variants (0/1, unbounded, bounded)
- Interval DP
- Bitmask DP for small sets
- DP on trees and DAGs

**Greedy**
- Interval scheduling
- Exchange arguments: proving that a greedy choice is safe
- Huffman-style merging with a heap

**Other techniques**
- Backtracking: permutations, combinations, subsets, and pruning
- Bit manipulation: XOR tricks, masks, and counting set bits
- Basic number theory: GCD, primes, modular arithmetic
- Tries for prefix search

---

## Phase 4: Mixed Practice and Mock Sessions (Ongoing)

Once the core topics feel familiar, the focus shifts to *mixed* problems, because real interviews do not announce the pattern.

- **Weekly mixed set:** 4 problems of unknown type, timed at 30 minutes each.
- **Mock sessions:** one 45-minute session a week, talking through my approach aloud while I code.
- **Review day:** one day a week with no new problems. I revisit the mistakes log and re-solve three older problems from scratch.

---

## Review Schedule

Techniques fade without repetition, so each solved problem goes back into the rotation:

| Revisit after | Action |
|---------------|--------|
| 1 day | Re-solve from memory, without notes |
| 3 days | Re-solve and time it |
| 7 days | Explain the solution aloud, then code it |
| 21 days | Solve a variant with a changed constraint |

Any problem I failed on the first attempt goes into `notes/mistakes.md` with three lines: what went wrong, the correct idea, and the signal that should have pointed to it.

---

## Measuring Progress

I track these in `progress.md` every week:

- Problems solved from scratch (not after reading the solution)
- Average time per Medium problem
- Number of problems I needed a hint for
- The pattern I struggled with most that week
- One thing I explained better than the week before

I treat a problem as *learned* only when I can solve it again a week later without notes.

---

## Problem Sources

- **The SET - A Winter problem set** (this repo's PDF), for structured daily work
- **LeetCode** (filter by tag and difficulty), for breadth and interview-style phrasing
- **NeetCode** roadmaps, as a cross-check on what to cover next
- **Codeforces** and **AtCoder** (Div 2 and ABC problems), for sharper reasoning under constraints
- **Books and lecture notes** for theory, such as the classic algorithms textbooks and university course materials

---

## Language and Tools

- **Language:** Python 3, using type hints in every signature
- **Testing:** a small test file per topic, with the example cases plus my own edge cases
- **Complexity:** write the big-O for time and space above each solution
- **Style:** clear variable names, no clever one-liners that hide the logic

---

## Principles

- **Understand before optimizing.** A correct brute force is a useful starting point.
- **Name the pattern.** Being able to say "this is a monotonic stack problem because..." matters more than the code itself.
- **Edge cases are the real test.** Empty inputs, single elements, duplicates, negative values, and maximum sizes come first.
- **Slow is fine.** Consistency beats intensity. Two solid problems a day outlasts a weekend of ten.
- **Be honest in the log.** A recorded mistake is more useful than a recorded success.

---

## Milestones

- **Week 4:** Finish the 50-problem set and explain every solution aloud.
- **Week 8:** Solve a Medium problem on any core topic within 30 minutes.
- **Week 12:** Solve mixed Medium problems under timed conditions, and explain the trade-offs in each approach.
- **Ongoing:** Keep the review schedule running and add one new pattern to the notes each week.
