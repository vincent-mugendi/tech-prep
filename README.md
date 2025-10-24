# 30 DAYS CHALLENGE - Technical Interview Mastery

**Repo structure:** `day-01/` … `day-30/` — each day is a small lesson + practice set.
**Focus:** learn *patterns*, write *pseudocode*, reflect, then implement. Not cramming problems — mastering the mental models.

---

## Quickstart (what to do first)

1. Clone repo.
2. Open `README.md` (this file) — follow Day 1.
3. For each day: work the daily checklist in order, commit small, and push a branch `day-XX` when ready.
4. Use `templates/` for consistent notes and commit messages.

---

## Philosophy & rules

* **Pseudocode-first.** Write a clear, interview-style pseudocode before coding. The goal is pattern fluency and reasoning.
* **Timebox:** 30–45 minutes per problem. If stuck after ~35–40m → peek solution → **re-solve next day from scratch**.
* **Reflect:** after each problem write `notes.md` with pattern, invariants, edge cases.
* **Score yourself** per problem (pattern id, correctness, time to implement).
* **Aim:** after 30 days you can identify the pattern for any new problem within 5 minutes and produce correct pseudocode confidently.

---

## Repo layout

```
tech-prep/
├─ README.md           <- this file
├─ templates/
│  ├─ pattern-template.md
│  └─ problem-template.md
├─ resources/
│  └─ cheat-sheet.md
├─ day-01/
│  ├─ readme.md        <- day's short guide
│  ├─ pattern.md       <- canonical pattern note + pseudocode
│  ├─ problems/
│  │  ├─ problem-1.md  <- pseudocode-first solution + tests
│  │  └─ problem-2.md
│  └─ commits.md
...
└─ day-30/
```

---

## Daily folder contents (each day includeS)

* `readme.md` — daily objective & timebox.
* `pattern.md` — canonical pattern(s) you practiced (use `templates/pattern-template.md`).
* `problems/` — 1–3 `problem-xxx.md` files (use `templates/problem-template.md`).
* `reflection.md` — what tripped you, 3 edge cases, 1 improvement to pseudocode.
* `commits.md` — example commit messages for the day.

---

## Daily routine (about 2.5–4 hours)

1. **Warmup (15–20m):** skim `pattern.md` for today’s pattern(s).
2. **Pseudocode lesson (30–45m):** write canonical pseudocode(s) in `pattern.md`.
3. **Problems (1–2.5h):** solve 1–3 problems (pseudocode first). Timeboxed.
4. **Reflect (20–30m):** fill `reflection.md`.
5. **Commit (5–10m):** small commit(s) with `day-XX` branch: e.g. `day-01/sliding-window: add pattern.md + 3 problems (pseudocode)`.

---

## Scoring rubric (self-assess per problem)

* Pattern ID (0–2): named correctly and justified.
* Pseudocode correctness (0–3): complete + edge cases.
* Complexity justification (0–1).
* Implementation time (0–2): <45 mins → full points.
  **Target score per problem ≥ 6/8 by Day 30.**

---

## Branch & commit workflow (recommended)

* Work on a local branch: `day-XX`.
* Make frequent small commits:

  * `day-01: add pattern sliding-window canonical pseudocode`
  * `day-01: add two-sum pseudocode + tests`
  * `day-01: add reflection`
* Merge to `main` via PR only when day tasks are complete.

---

## Templates (you’ll find in `templates/` — or create them)

* `pattern-template.md` (pattern name, description, when to use, pseudocode, invariants, complexity, edge cases, example problems)
* `problem-template.md` (problem name, difficulty, pattern(s), approach, pseudocode, complexity, sample tests, afterthoughts)

---

## 30-Day Schedule (Day 1 → Day 30)

Below is a compact day-by-day schedule. Each day lists: **Objective / Pattern(s) / Problems (LeetCode IDs)**. For each problem, start with pseudocode + explanation, then implement.

1. **Day 01 — Arrays: Two Pointers / Sliding Window**
   Patterns: two-pointers, sliding-window, window invariants.
   Problems: `121 (Best Time to Buy and Sell Stock)`, `11 (Container With Most Water)`, `3 (Longest Substring Without Repeating Characters)`

2. **Day 02 — Arrays: Sliding Window / Prefix Sum**
   Patterns: sliding-window, prefix-sum.
   Problems: `53 (Maximum Subarray)`, `567 (Permutation in String)`, `76 (Minimum Window Substring)`

3. **Day 03 — Hashmaps & Sets I**
   Patterns: hash lookup, frequency maps, complements.
   Problems: `1 (Two Sum)`, `49 (Group Anagrams)`, `560 (Subarray Sum Equals K)`

4. **Day 04 — Hashmaps & Sets II (frequency & prefix-sum combo)**
   Patterns: freq maps, prefix-sum pairing, top-K.
   Problems: `238 (Product of Array Except Self)`, `128 (Longest Consecutive Sequence)`, `347 (Top K Frequent Elements)`

5. **Day 05 — Stacks I**
   Patterns: stack for state, monotonic stacks, auxiliary stacks.
   Problems: `20 (Valid Parentheses)`, `155 (Min Stack)`, `739 (Daily Temperatures)`

6. **Day 06 — Queues & Monotonic Patterns**
   Patterns: monotonic queue, circular behavior, eval stacks/queues.
   Problems: `239 (Sliding Window Maximum)`, `150 (Evaluate Reverse Polish Notation)`, `22 (Generate Parentheses)`

7. **Day 07 — Review + Mock**
   Tasks: Re-solve `3`, `49`, `739` (pseudocode-only re-solve + implement 1 under time). Mock: pick 1 random from Days 1–6, solve within 45m.

8. **Day 08 — Binary Tree Basics**
   Patterns: tree recursion, base case + combine.
   Problems: `104 (Maximum Depth of Binary Tree)`, `100 (Same Tree)`, `543 (Diameter of Binary Tree)`

9. **Day 09 — Binary Tree Traversals**
   Patterns: BFS level-order, recursion templates.
   Problems: `102 (Binary Tree Level Order Traversal)`, `230 (Kth Smallest in BST)`, `98 (Validate BST)`

10. **Day 10 — Binary Tree Advanced (combine recursion patterns)**
    Patterns: recursion with state return values.
    Problems: `236 (Lowest Common Ancestor)`, `124 (Binary Tree Maximum Path Sum)` (hard). Add one custom medium (reconstruct tree) if time.

11. **Day 11 — Graphs I: DFS / Connectivity**
    Patterns: DFS recursion, visited sets.
    Problems: `200 (Number of Islands)`, `133 (Clone Graph)`, `207 (Course Schedule)`

12. **Day 12 — Graphs II: Multi-source BFS / Flood-fill**
    Patterns: BFS, multi-source BFS, level-tracking.
    Problems: `417 (Pacific Atlantic Water Flow)`, `994 (Rotting Oranges)`, `210 (Course Schedule II)`

13. **Day 13 — Graph Shortest Path & Topological**
    Patterns: BFS shortest path, Dijkstra intuition, topological ordering.
    Problems: `1091 (Shortest Path in Binary Matrix)`, `743 (Network Delay Time)`, `127 (Word Ladder)` (hard)

14. **Day 14 — Review + Mock (trees & graphs)**
    Tasks: Re-solve `102`, `200`, `207` under time. Mock: 1 tree + 1 graph in 90 minutes.

15. **Day 15 — DP I: 1D & simple recurrence**
    Patterns: DP 1D, memo vs tabulation, base cases.
    Problems: `70 (Climbing Stairs)`, `198 (House Robber)`, `322 (Coin Change)`

16. **Day 16 — DP II: sequences & strings**
    Patterns: LIS/LCS template, subproblem decomposition.
    Problems: `300 (Longest Increasing Subsequence)`, `1143 (Longest Common Subsequence)`, `72 (Edit Distance)` (hard)

17. **Day 17 — DP III: grids & 2D DP**
    Patterns: grid DP, state reduction.
    Problems: `62 (Unique Paths)`, `64 (Minimum Path Sum)`, `221 (Maximal Square)`

18. **Day 18 — Sorting & Binary Search / Search in answer space**
    Patterns: binary search on index/answer, use sorted property.
    Problems: `33 (Search in Rotated Sorted Array)`, `153 (Find Minimum in Rotated Sorted Array)`, `215 (Kth Largest Element in an Array)`

19. **Day 19 — Greedy / Intervals**
    Patterns: greedy proofs, sorting + sweepline.
    Problems: `56 (Merge Intervals)`, `435 (Non-overlapping Intervals)`, `55 (Jump Game)`

20. **Day 20 — Backtracking & Candidate Generation**
    Patterns: backtracking template (choose/make/unmake).
    Problems: `78 (Subsets)`, `46 (Permutations)`, `51 (N-Queens)` (hard)

21. **Day 21 — Review + Mock (DP & backtracking)**
    Tasks: Re-solve `198`, `72`, `46`. Mock: 1 DP + 1 Greedy in 90 minutes.

22. **Day 22 — Mock Drills I (mix)**
    Tasks: Mock 1: `739` + `200` (timed). Mock 2: `322` (timed).

23. **Day 23 — Mock Drills II (mix)**
    Tasks: Mock 1: `46` + `33`. Mock 2: `207`.

24. **Day 24 — Mixed Patterns (compose patterns)**
    Tasks: practice problems that combine ideas.
    Problems: `238 (Product of Array Except Self)`, `230 (Kth Smallest in BST)`, `127 (Word Ladder)`

25. **Day 25 — Weak-spot fix day (deep review)**
    Tasks: Identify top 3 problems you failed or felt weakest on. Re-learn pattern(s) + re-solve them from scratch. Document `weak-spots.md`.

26. **Day 26 — Mock Drills III**
    Tasks: Mock 1: `300 (LIS)`. Mock 2: `56 (Merge Intervals)` + `124 (Tree Max Path)`.

27. **Day 27 — Mock Drills IV**
    Tasks: Mock 1: `76 (Minimum Window Substring)`. Mock 2: `1091 (Shortest Path Binary Matrix)`.

28. **Day 28 — Final Simulation**
    Tasks: 2 full interview mocks (45 min each). Score both. Start your `cheat-sheet.md` with 20 patterns.

29. **Day 29 — Finalize cheat-sheet, write “how I think” doc**
    Tasks: Produce `resources/cheat-sheet.md` (20 patterns, 1-line trigger signs, complexities). Create `how-i-think.md` describing your interview approach.

30. **Day 30 — Presentation & repo polish**
    Tasks: Clean up folders, finalize `README.md`, tag `v1.0`, create `day-30-summary.md` with lessons learned, top 10 takeaways, and a short screencast/script to teach one pattern.

---

## How to write a `problem-xxx.md` (use `templates/problem-template.md`)

* Start with single-line pattern identification and one-line approach justification.
* Write canonical pseudocode (clear variable names, no language-specific syntax).
* Add complexity analysis and 4 test cases (incl edge cases).
* Add a small reflection: what tripped you? next step? variations?

**Example pseudocode snippet (sliding-window canonical):**

```
function slidingWindow(arr):
    left = 0
    best = INITIAL
    for right from 0 to n-1:
        add(arr[right])
        while windowInvalid():
            remove(arr[left])
            left += 1
        best = update(best)
    return best
```

---

## Productivity tips

* Record yourself explaining the pseudocode for one problem/day (30–60s). Playback once a week.
* Use spaced repetition: re-solve 1 old problem/day (random).
* When peeking solutions, **only read the first 30–40%** to get a hint. Then close and re-solve next day.

---

## Final deliverables by Day 30

* `resources/cheat-sheet.md` — 20 patterns + triggers + complexities.
* `day-01` … `day-30` — each with `pattern.md`, `problems/`, `reflection.md`.
* `day-30-summary.md` — top 10 lessons, weak spots fixed, score summary.
* Tag release `v1.0`.

---
