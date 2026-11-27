# DSA — Patterns, Study Sheets & Easy-to-Hard Interview Guide

> **Core principle:** Learn reusable patterns, not isolated problems. Recognizing the underlying pattern turns unfamiliar interview questions into familiar templates.

---

## Table of Contents

- [PRIME Big Tech Interview Prep Framework](#prime-big-tech-interview-prep-framework)
- [Quick Reference: 19 Essential DSA Patterns](#quick-reference-19-essential-dsa-patterns)
- [🟢 Level 1: Easy — Fundamentals](#-level-1-easy--fundamentals)
  - [1. Arrays & Strings (Fundamentals & Pattern Matching)](#1-arrays--strings-fundamentals--pattern-matching)
  - [2. Hashing (Hash Maps & Hash Sets) — Pattern 6](#2-hashing-hash-maps--hash-sets--pattern-6)
  - [3. Two Pointers — Pattern 2](#3-two-pointers--pattern-2)
  - [4. Sliding Window — Pattern 1](#4-sliding-window--pattern-1)
  - [5. Stack, Monotonic Stack & Queue / Deque — Pattern 7](#5-stack-monotonic-stack--queue--deque--pattern-7)
  - [6. Linked List Patterns (In-Place Reversal & Merge) — Pattern 14](#6-linked-list-patterns-in-place-reversal--merge--pattern-14)
  - [7. Fast & Slow Pointers — Pattern 3](#7-fast--slow-pointers--pattern-3)
  - [8. Basic Recursion & Divide and Conquer](#8-basic-recursion--divide-and-conquer)
- [🟡 Level 2: Medium — Applied & Trade-offs](#-level-2-medium--applied--trade-offs)
  - [9. Binary Search — Pattern 4](#9-binary-search--pattern-4)
  - [10. Kadane's Algorithm](#10-kadanes-algorithm)
  - [11. Prefix Sum — Pattern 5](#11-prefix-sum--pattern-5)
  - [12. Merge Intervals — Pattern 13](#12-merge-intervals--pattern-13)
  - [13. Greedy — Pattern 12](#13-greedy--pattern-12)
  - [14. Heap / Priority Queue — Pattern 11](#14-heap--priority-queue--pattern-11)
  - [15. Trees (DFS, BFS, Paths & BST)](#15-trees-dfs-bfs-paths--bst)
  - [16. Backtracking — Pattern 10](#16-backtracking--pattern-10)
- [🔴 Level 3: Hard — System Design, Scale & Production](#-level-3-hard--system-design-scale--production)
  - [17. BFS (Breadth-First Search) — Pattern 8](#17-bfs-breadth-first-search--pattern-8)
  - [18. DFS (Depth-First Search) — Pattern 9](#18-dfs-depth-first-search--pattern-9)
  - [19. Graph Patterns & Shortest Paths — Pattern 16](#19-graph-patterns--shortest-paths--pattern-16)
  - [20. Topological Sort — Pattern 17](#20-topological-sort--pattern-17)
  - [21. Union Find (Disjoint Set Union) — Pattern 18](#21-union-find-disjoint-set-union--pattern-18)
  - [22. Dynamic Programming — Pattern 15](#22-dynamic-programming--pattern-15)
  - [23. Trie (Prefix Tree) — Pattern 19](#23-trie-prefix-tree--pattern-19)
  - [24. Bit Manipulation](#24-bit-manipulation)
  - [25. Range Structures: Segment Tree & Fenwick Tree (BIT)](#25-range-structures-segment-tree--fenwick-tree-bit)

---

## PRIME Big Tech Interview Prep Framework

- **P — Patterns:** Start with curated problem sets (Blind 75, Grind 75, LeetCode Top Interview 150, NeetCode 150/250) focusing on arrays & hashing, sliding window, two pointers, trees (DFS/BFS), binary search, DP, and graphs.
- **R — Resources:** Use structured references such as Tech Interview Handbook, Coding Interview University, System Design Primer, and *Cracking the Coding Interview*, paired with hands-on LeetCode practice.
- **I — Real Interview Questions by Company:** Research recent company-specific questions and interview loops on Glassdoor, Reddit (`r/cscareerquestions`, `r/leetcode`), and Team Blind.
- **M — Mock Interviews (Say Answers Out Loud):** Practice thinking aloud under time pressure via peer mock platforms (Pramp, Exponent, CScareers.dev Discord, NeetCode Discord, Product Haven).
- **E — Experience Matching (Behavioral):** Prepare the 30 most common behavioral questions using **STAR** (Situation, Task, Action, Result) and **CARL** (Context, Action, Result, Learning) formats, and map your resume skills directly to job descriptions.

---

## Quick Reference: 19 Essential DSA Patterns

| # | Pattern | Core Signal / Use Case | Difficulty Tier |
| :- | :--- | :--- | :--- |
| 1 | **Sliding Window** | Contiguous subarray / substring, fixed or variable window | 🟢 Level 1 |
| 2 | **Two Pointers** | Sorted arrays, pair sums, in-place partitioning | 🟢 Level 1 |
| 3 | **Fast & Slow Pointers** | Linked list cycle detection, middle element, palindrome list | 🟢 Level 1 |
| 4 | **Binary Search** | Sorted arrays, rotated arrays, monotonic search space | 🟡 Level 2 |
| 5 | **Prefix Sum** | Range sum queries, subarray sum equals `K` | 🟡 Level 2 |
| 6 | **Hashing** | Frequency counts, `O(1)` lookup, duplicate detection | 🟢 Level 1 |
| 7 | **Stack / Monotonic Stack** | Next greater/smaller element, balanced brackets, expressions | 🟢 Level 1 |
| 8 | **BFS (Breadth-First Search)** | Shortest path (unweighted), level-order traversal, grid spread | 🔴 Level 3 |
| 9 | **DFS (Depth-First Search)** | Exhaustive path exploration, connected components, cycle check | 🔴 Level 3 |
| 10 | **Backtracking** | Permutations, combinations, subsets, constraint puzzles | 🟡 Level 2 |
| 11 | **Heap / Priority Queue** | Kth largest/smallest, Top K, K-way merge, scheduling | 🟡 Level 2 |
| 12 | **Greedy** | Locally optimal choice, jump games, activity selection | 🟡 Level 2 |
| 13 | **Intervals** | Merge overlapping intervals, meeting rooms, intersections | 🟡 Level 2 |
| 14 | **Linked List Patterns** | In-place reversal, K-group reversal, merging sorted lists | 🟢 Level 1 |
| 15 | **Dynamic Programming** | Optimal substructure + overlapping subproblems (1D, 2D, Knapsack) | 🔴 Level 3 |
| 16 | **Graph Patterns** | Adjacency list/matrix, Dijkstra, Bellman-Ford, MST | 🔴 Level 3 |
| 17 | **Topological Sort** | DAG ordering, course prerequisites, task dependencies | 🔴 Level 3 |
| 18 | **Union Find** | Dynamic connectivity, disjoint sets, undirected cycle detection | 🔴 Level 3 |
| 19 | **Trie** | Prefix search, autocomplete, word dictionary, bit-trie XOR | 🔴 Level 3 |

---

## 🟢 Level 1: Easy — Fundamentals

### 1. Arrays & Strings (Fundamentals & Pattern Matching)

- **Simple explanation:** Arrays store elements in contiguous memory for `O(1)` random access, while strings are character arrays where pattern matching, palindrome checks, and in-place compression appear frequently.
- **Key details / Trade-offs:**
  - **When to use:** Traversal, in-place swaps, string compression, and substring pattern matching (KMP / Rabin-Karp / Z-algorithm for `O(n + m)` matching vs `O(n * m)` naive).
  - **Complexity:** `O(n)` single-pass traversal; `O(n + m)` for KMP string matching; `O(1)` extra space for in-place array/string ops (note strings are immutable in Java/Python, requiring `O(n)` builder space).
  - **Practice Problems (LC / GFG):**
    - *String Two Pointers:* Valid Palindrome (LC 125), Reverse Words in a String (LC 151), String Compression (LC 443).
    - *Pattern Matching:* Find Index of First Occurrence (LC 28), Repeated String Match (LC 686), Repeated Substring Pattern (LC 459).
- **Interview tip:** Clarify whether strings are ASCII or Unicode and whether in-place modification is expected (since strings are immutable in Java/Python).

---

### 2. Hashing (Hash Maps & Hash Sets) — Pattern 6

- **Simple explanation:** Hashing maps keys to array indices via a hash function, giving `O(1)` average-case lookups, insertions, and frequency counting to eliminate nested `O(n^2)` loops.
- **Key details / Trade-offs:**
  - **When to use:** Checking duplicates, counting character/element frequencies, grouping anagrams, or finding complements (`target - num`).
  - **Trade-offs:** `O(n)` time at the cost of `O(n)` space; worst-case `O(n)` lookup on hash collisions (rare with good hash functions). Sorting is an `O(n log n)` / `O(1)`-space alternative when memory is tight.
  - **Practice Problems (LC / GFG):**
    - *Frequency:* Two Sum (LC 1), Group Anagrams (LC 49), Top K Frequent Elements (LC 347), First Unique Character (LC 387), Max Number of Balloons (LC 1189), Longest Palindrome (LC 409), Ransom Note (LC 383).
    - *Lookup / Set:* Longest Consecutive Sequence (LC 128), Contains Duplicate (LC 217), Insert Delete GetRandom `O(1)` (LC 380).
- **Interview tip:** Always state that hash table operations are `O(1)` *amortized / average*, and mention `O(n)` space as the trade-off for avoiding `O(n log n)` sorting.

---

### 3. Two Pointers — Pattern 2

- **Simple explanation:** Two Pointers uses two indices moving toward each other or in the same direction to process pairs, partitions, or duplicates in a single `O(n)` pass with `O(1)` space.
- **Key details / Trade-offs:**
  - **When to use:** Sorted arrays/strings, pair/triplet sum problems, in-place deduplication, or 3-way partitioning (Dutch National Flag).
  - **Complexity:** `O(n)` time (or `O(n^2)` for 3Sum after `O(n log n)` sort), `O(1)` auxiliary space.
  - **Template:**
    ```java
    int left = 0, right = n - 1;
    while (left < right) {
        int sum = arr[left] + arr[right];
        if (sum == target) return new int[]{left, right};
        else if (sum < target) left++;
        else right--;
    }
    return new int[]{-1, -1};
    ```
  - **Common Interview Problems (Q5–Q9):**
    - **Q5.** Two Sum II — Sorted Array (LC 167)
    - **Q6.** Remove Duplicates from Sorted Array (LC 26 / 80 / 83)
    - **Q7.** 3Sum / 3Sum Closest (LC 15 / 16)
    - **Q8.** Container With Most Water (LC 11)
    - **Q9.** Valid Palindrome (LC 125)
  - **Additional Practice (LC / GFG):** Rearrange 0s and 1s (GFG), Squaring a Sorted Array (LC 977), Triplets with Smaller Sum (GFG), Subarray Product Less Than K (LC 713), Sort Colors / Dutch National Flag (LC 75), 4Sum (LC 18), Backspace String Compare (LC 844), Shortest Unsorted Continuous Subarray (LC 581).
- **Interview tip:** Explain *why* moving a pointer is safe (e.g., in a sorted array, `left++` strictly increases the sum and `right--` strictly decreases it, so no valid pair is skipped).

---

### 4. Sliding Window — Pattern 1

- **Simple explanation:** Sliding Window maintains a contiguous subarray or substring between `left` and `right` pointers, updating state incrementally in `O(n)` instead of recomputing from scratch in `O(n^2)`.
- **Key details / Trade-offs:**
  - **When to use:** Contiguous subarray/substring problems asking for max/min length, sum, or count satisfying a condition (fixed size `k` or variable size).
  - **Complexity:** `O(n)` time (each element enters and leaves the window at most once), `O(1)` or `O(k)` space (for a frequency map).
  - **Template:**
    ```java
    int left = 0, result = 0;
    for (int right = 0; right < n; right++) {
        // Expand window with nums[right]
        update(window, nums[right]);
        while (conditionNotMet) {
            // Shrink window from left
            update(window, nums[left]);
            left++;
        }
        result = Math.max(result, right - left + 1);
    }
    ```
  - **Common Interview Problems (Q1–Q4):**
    - **Q1.** Maximum Sum Subarray of Size K (GFG)
    - **Q2.** Longest Substring with K Unique Characters (GFG)
    - **Q3.** Smallest Subarray with Given Sum (LC 209)
    - **Q4.** Count Subarrays with Sum = K *(note: use Prefix Sum + HashMap if negatives exist)*
  - **Additional Practice (LC / GFG):** Maximum Average Subarray I (LC 643), Longest Substring Without Repeating Characters (LC 3), Minimum Window Substring (LC 76), Fruits into Baskets (LC 904), Longest Repeating Character Replacement (LC 424), Max Consecutive Ones III (LC 1004), Permutation in String (LC 567), Find All Anagrams in a String (LC 438), Substring with Concatenation of All Words (LC 30).
- **Interview tip:** Sliding Window requires monotonicity when shrinking—if the array contains negative numbers, standard Sliding Window breaks for sum targets and you must switch to Prefix Sum + HashMap (or Monotonic Deque).

---

### 5. Stack, Monotonic Stack & Queue / Deque — Pattern 7

- **Simple explanation:** A Stack (LIFO) tracks nested state like brackets and expressions, while a Monotonic Stack/Deque keeps elements in sorted order to find the next greater/smaller element or sliding window max in `O(n)`.
- **Key details / Trade-offs:**
  - **When to use:** Validating parentheses, evaluating Reverse Polish Notation / calculators, Next Greater/Smaller Element, histogram area, and sliding window maximum (Deque).
  - **Complexity:** `O(n)` time (each element is pushed and popped at most once), `O(n)` space.
  - **Practice Problems (LC / GFG):**
    - *Expressions & Cleanup:* Valid Parentheses (LC 20), Evaluate RPN (LC 150), Basic Calculator (LC 224), Remove All Adjacent Duplicates (LC 1047 / 1209), Simplify Path (LC 71), Remove K Digits (LC 402), Reverse a String (GFG), Remove Nodes From Linked List (LC 2487).
    - *Monotonic Stack:* Daily Temperatures (LC 739), Largest Rectangle in Histogram (LC 84), Online Stock Span (LC 901), Next Greater Element I & II (LC 496, 503), Trapping Rain Water (LC 42).
    - *Queue / Deque:* Number of Recent Calls (LC 933), Sliding Window Maximum (LC 239), Shortest Subarray with Sum ≥ K (LC 862).
- **Interview tip:** When you see "next greater/smaller element" or "nearest boundary to the left/right," immediately think Monotonic Stack and store *indices* (not values) so you can compute distances/widths.

---

### 6. Linked List Patterns (In-Place Reversal & Merge) — Pattern 14

- **Simple explanation:** Linked List problems test pointer manipulation without extra memory—most reduce to dummy head nodes, in-place pointer reversal (`prev`, `curr`, `next`), or merging sorted lists.
- **Key details / Trade-offs:**
  - **When to use:** Reversing a full list or sublist, reversing in K-groups, merging sorted lists, rotating lists.
  - **Complexity:** `O(n)` time (or `O(n log k)` for merging `k` lists), `O(1)` extra space for in-place operations.
  - **Practice Problems (LC / GFG):**
    - *Reversal:* Reverse Linked List (LC 206), Reverse Linked List II (LC 92), Swap Nodes in Pairs (LC 24), Reverse Nodes in k-Group (LC 25), Reverse Nodes in Even Length Groups (LC 2074), Rotate List (LC 61).
    - *Merge / Sort:* Merge Two Sorted Lists (LC 21), Merge k Sorted Lists (LC 23), Sort List (LC 148).
- **Interview tip:** Always use a `dummy` node pointing to `head` whenever the head itself might change (deletions, merges, reversals)—it eliminates edge-case null checks.

---

### 7. Fast & Slow Pointers — Pattern 3

- **Simple explanation:** Fast & Slow Pointers (Floyd's Tortoise and Hare) advance two pointers at different speeds (`1` step vs `2` steps) to detect cycles or find midpoints in `O(n)` time and `O(1)` space.
- **Key details / Trade-offs:**
  - **When to use:** Cycle detection in linked lists or number sequences, finding the cycle entry point, finding the middle node, or checking linked-list palindromes.
  - **Complexity:** `O(n)` time, `O(1)` space.
  - **Template (Floyd's Cycle Detection):**
    ```python
    slow = fast = head
    while fast is not None and fast.next is not None:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False
    ```
  - **Common Interview Problems (Q10–Q14):**
    - **Q10.** Linked List Cycle — Floyd's Algorithm (LC 141)
    - **Q11.** Middle of the Linked List (LC 876)
    - **Q12.** Palindrome Linked List (LC 234)
    - **Q13.** Linked List Cycle II — Start of Cycle (LC 142)
    - **Q14.** Remove Nth Node From End of List (LC 19 — fixed-gap two pointers)
  - **Additional Practice (LC / GFG):** Happy Number (LC 202), Find the Duplicate Number (LC 287), Reorder List (LC 143), Circular Array Loop (LC 457).
- **Interview tip:** For LC 142 (Start of Cycle), be ready to explain *why* resetting one pointer to `head` and moving both at speed `1` meets at the cycle entrance (`distance(head, entry) == distance(meeting, entry) mod cycle_len`).

---

### 8. Basic Recursion & Divide and Conquer

- **Simple explanation:** Recursion solves a problem by breaking it into smaller self-similar subproblems down to a base case; Divide and Conquer splits the input into independent halves and combines their results.
- **Key details / Trade-offs:**
  - **When to use:** Tree/list recursive definitions, Quickselect/Mergesort, inversion counting, or foundational string/array recursion.
  - **Trade-offs:** Clean code vs `O(depth)` call-stack space (risk of stack overflow on deep inputs without tail-call optimization or iterative conversion).
  - **Practice Problems (LC / GFG):**
    - *Basic Recursion:* Fibonacci Number (LC 509), Palindrome String (GFG), Check if Array is Sorted (GFG), Sum of Digits (GFG), Remove Character Occurrences (GFG).
    - *Divide & Conquer:* Sort List / Merge Sort (LC 148), Kth Largest Element / Quickselect (LC 215), Count of Smaller Numbers After Self (LC 315).
- **Interview tip:** Always state your **base case** first when writing recursive code, then clearly define the recurrence relation and stack-space complexity.

---

## 🟡 Level 2: Medium — Applied & Trade-offs

### 9. Binary Search — Pattern 4

- **Simple explanation:** Binary Search halves a monotonic search space at each step, achieving `O(log n)` lookup on sorted arrays—or `O(n log(max - min))` when binary searching on an answer space.
- **Key details / Trade-offs:**
  - **When to use:** Sorted/rotated arrays, finding first/last occurrence, peak elements, 2D sorted matrices, and "minimize the maximum / maximize the minimum" problems (Binary Search on Answer).
  - **Complexity:** `O(log n)` time for index search (`O(n log R)` for Binary Search on Answer), `O(1)` space.
  - **Template:**
    ```java
    int binarySearch(int[] arr, int target) {
        int left = 0, right = arr.length - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2; // avoids overflow
            if (arr[mid] == target) return mid;
            else if (arr[mid] < target) left = mid + 1;
            else right = mid - 1;
        }
        return -1;
    }
    ```
  - **Common Interview Problems (Q15–Q19):**
    - **Q15.** Find First and Last Position of Element (LC 34)
    - **Q16.** Find Minimum / Maximum in Sorted or Rotated Array (LC 153)
    - **Q17.** Search in Rotated Sorted Array (LC 33)
    - **Q18.** Find Peak Element (LC 162 / 852)
    - **Q19.** Sqrt(x) using Binary Search (LC 69)
  - **Additional Practice (LC / GFG):** Binary Search (LC 704), Ceiling in Sorted Array (GFG), Count Occurrences (GFG), Infinite Sorted Array (GFG), Rotation Count (GFG), Koko Eating Bananas (LC 875), Min Days to Make m Bouquets (LC 1482), Aggressive Cows (GFG), H-Index II (LC 275), Max Candies Allocated to K Children (LC 2226), Capacity To Ship Packages Within D Days (LC 1011), Book Allocation (GFG), Split Array Largest Sum (LC 410), Search a 2D Matrix I & II (LC 74, 240), Kth Smallest Element in Sorted Matrix (LC 378), Kth Smallest in Multiplication Table (LC 668), Median of Two Sorted Arrays (LC 4).
- **Interview tip:** Use `mid = left + (right - left) / 2` to prevent integer overflow, and explicitly verify your loop invariant (`left <= right` vs `left < right`) so you never hit an infinite loop.

---

### 10. Kadane's Algorithm

- **Simple explanation:** Kadane's Algorithm scans an array once, deciding at each index whether to extend the current subarray or start fresh, finding the maximum (or minimum) contiguous subarray sum in `O(n)` time and `O(1)` space.
- **Key details / Trade-offs:**
  - **When to use:** Maximum/minimum contiguous subarray sum, maximum circular subarray sum (`max(normal_max, total_sum - normal_min)`), or max product subarray (tracking both `curMax` and `curMin` due to negative numbers).
  - **Complexity:** `O(n)` time, `O(1)` space.
  - **Practice Problems (LC / GFG):** Maximum Subarray (LC 53), Minimum Subarray Sum (GFG), Maximum Product Subarray (LC 152), Maximum Subarray Sum with One Deletion (LC 1186), Maximum Absolute Sum of Any Subarray (LC 1749), Maximum Sum Circular Subarray (LC 918).
- **Interview tip:** Remember the all-negative array edge case—initialize `best = nums[0]` and `cur = nums[0]` (not `0`) unless empty subarrays are allowed.

---

### 11. Prefix Sum — Pattern 5

- **Simple explanation:** A Prefix Sum array precomputes cumulative sums (`prefix[i] = prefix[i-1] + arr[i]`) so any contiguous range sum `(l, r)` can be answered in `O(1)` time.
- **Key details / Trade-offs:**
  - **When to use:** Multiple range sum queries on immutable arrays/matrices, or counting subarrays whose sum equals `K` (combined with a HashMap storing `{prefix_sum: count}`).
  - **Complexity:** `O(n)` preprocessing, `O(1)` per query, `O(n)` space (or `O(m * n)` for 2D matrix prefix sums).
  - **Template:**
    ```java
    prefix[0] = arr[0];
    for (int i = 1; i < n; i++) prefix[i] = prefix[i - 1] + arr[i];
    // Query (l, r) inclusive:
    int sum = prefix[r] - (l > 0 ? prefix[l - 1] : 0);
    ```
  - **Common Interview Problems (Q20–Q24):**
    - **Q20.** Range Sum Query — Immutable (LC 303)
    - **Q21.** Range Sum Query 2D — Immutable (LC 304)
    - **Q22.** Subarray Sum Equals K (LC 560)
    - **Q23.** Minimum Size Subarray Sum (LC 209 — Sliding Window for positives; Prefix Sum + Monotonic Deque LC 862 for negatives)
    - **Q24.** Product of Array Except Self (LC 238 — prefix & suffix products)
  - **Additional Practice (LC / GFG):** Find Pivot Index (LC 724), Subarray Sums Divisible by K (LC 974), Contiguous Array (LC 525), Shortest Subarray with Sum ≥ K (LC 862), Count of Range Sum (LC 327).
- **Interview tip:** When combining Prefix Sum with a HashMap for LC 560, always seed `map.put(0, 1)` before the loop to handle subarrays starting at index `0`.

---

### 12. Merge Intervals — Pattern 13

- **Simple explanation:** Interval problems sort intervals by start (or end) time and linearly scan to merge overlaps (`curr.start <= prev.end`), insert new intervals, or track concurrent active intervals.
- **Key details / Trade-offs:**
  - **When to use:** Merging overlapping time ranges, finding intersections between two interval lists, or calculating minimum meeting rooms / peak CPU load.
  - **Complexity:** `O(n log n)` time (dominated by sorting), `O(n)` space for output (or `O(n)` heap for room scheduling).
  - **Practice Problems (LC / GFG):** Merge Intervals (LC 56), Insert Interval (LC 57), Interval List Intersections (LC 986), Overlapping Intervals (GFG), Minimum Meeting Rooms (GFG / LC 253), Maximum CPU Load (GFG), Employee Free Time (LC 759).
- **Interview tip:** Clarify whether touching intervals like `[1, 4]` and `[4, 5]` count as overlapping (`<=` vs `<`), as this varies between "merge intervals" and "meeting rooms."

---

### 13. Greedy — Pattern 12

- **Simple explanation:** Greedy algorithms make the locally optimal choice at each step without backtracking, working whenever a problem satisfies the greedy-choice property and optimal substructure.
- **Key details / Trade-offs:**
  - **When to use:** Activity/interval scheduling (sort by earliest end time), Jump Game reachability, fractional knapsack, and greedy + heap task scheduling.
  - **Trade-offs:** Fast `O(n)` or `O(n log n)` runtime and minimal space, but fails when local choices block a global optimum (e.g., 0/1 Knapsack or Coin Change with arbitrary denominations—use DP instead).
  - **Practice Problems (LC / GFG):** Merge Intervals (LC 56), Non-overlapping Intervals (LC 435), Minimum Number of Arrows to Burst Balloons (LC 452), Jump Game I & II (LC 55, 45), Jump Game III (LC 1306), Task Scheduler (LC 621), Maximum Number of Events That Can Be Attended (LC 1353), Course Schedule III (LC 630), Lemonade Change (LC 860), Assign Cookies (LC 455), Fractional Knapsack (GFG).
- **Interview tip:** Briefly justify *why* your greedy choice is safe (exchange argument) or give a counterexample showing why a naive greedy approach fails before switching to DP.

---

### 14. Heap / Priority Queue — Pattern 11

- **Simple explanation:** A Heap (Priority Queue) is a complete binary tree that maintains the minimum or maximum element at the root in `O(log n)` per insert/delete and `O(1)` per peek.
- **Key details / Trade-offs:**
  - **When to use:** Top K / Kth largest or smallest (use a min-heap of size `k` for Kth largest in `O(n log k)`), K-way merge of sorted lists, two-heap streaming median, and greedy scheduling.
  - **Complexity:** `O(log n)` insert/pop, `O(1)` peek, `O(n)` heapify, `O(k)` or `O(n)` space.
  - **Template:**
    ```java
    PriorityQueue<Integer> minHeap = new PriorityQueue<>();
    minHeap.offer(x); // O(log n)
    int top = minHeap.peek(); // O(1)
    int min = minHeap.poll(); // O(log n)
    ```
  - **Common Interview Problems (Q25–Q29):**
    - **Q25.** Kth Largest Element in an Array (LC 215)
    - **Q26.** Merge k Sorted Lists (LC 23)
    - **Q27.** Top K Frequent Elements (LC 347)
    - **Q28.** Dijkstra's Shortest Path (LC 743)
    - **Q29.** Find Median from Data Stream (LC 295 — max-heap for lower half, min-heap for upper half)
  - **Additional Practice (LC / GFG):** Kth Smallest (GFG), Top K Frequent Words (LC 692), K Closest Points to Origin (LC 973), Find K Closest Elements (LC 658), The K Weakest Rows in a Matrix (LC 1337), Merge K Sorted Arrays (GFG), Kth Smallest in Sorted Matrix (LC 378), Last Stone Weight (LC 1046), Task Scheduler (LC 621), Reorganize String (LC 767), Minimum Number of Refueling Stops (LC 871), IPO (LC 502), Course Schedule III (LC 630), Sliding Window Median (LC 480), Meeting Rooms II (LC 253), Smallest Range Covering Elements from K Lists (LC 632).
- **Interview tip:** To find the **Kth largest** element, use a **min-heap** of size `k` (evicting smaller elements so the `k`th largest sits at the root), not a max-heap of size `n`.

---

### 15. Trees (DFS, BFS, Paths & BST)

- **Simple explanation:** Binary trees and Binary Search Trees (BSTs) are acyclic hierarchical structures solved either recursively via DFS (pre/in/post-order, bottom-up return values) or iteratively via BFS (level-order queue).
- **Key details / Trade-offs:**
  - **When to use:** Tree traversals, structural checks (symmetry, balance, completeness), Lowest Common Ancestor (LCA), root-to-leaf or any-node path sums, and BST properties (inorder traversal yields sorted order).
  - **Complexity:** `O(n)` time (visits each node once), `O(h)` space for DFS (`O(log n)` balanced, `O(n)` skewed) or `O(w)` max width for BFS.
  - **Practice Problems (LC / GFG):**
    - *Traversals:* Inorder / Preorder / Postorder (LC 94, 144, 145), Level Order I & II (LC 102, 107), Zigzag Level Order (LC 103), Binary Tree Right Side View (LC 199).
    - *Properties & Structure:* Min/Max Depth (LC 111, 104), Balanced Binary Tree (LC 110), Diameter of Binary Tree (LC 543), Completeness of Binary Tree (LC 958), Invert Tree (LC 226), Symmetric Tree (LC 101), Same Tree (LC 100), Subtree of Another Tree (LC 572), Flip Equivalent (LC 951).
    - *Paths & LCA:* Path Sum I & II (LC 112, 113), Sum Root to Leaf Numbers (LC 129), Binary Tree Maximum Path Sum (LC 124), Count Good Nodes (LC 1448), Binary Tree Paths (LC 257), LCA of Binary Tree (LC 236), LCA of Deepest Leaves (LC 1123).
    - *BST & Construction:* Search in BST (LC 700), LCA of BST (LC 235), Two Sum IV (LC 653), Kth Smallest in BST (LC 230), Validate BST (LC 98), Recover BST (LC 99), Construct from Pre+In / Post+In (LC 105, 106), Sorted Array to BST (LC 108).
- **Interview tip:** Distinguish between *top-down* DFS (passing state down, e.g., target sum or min/max bounds for Validate BST) and *bottom-up* DFS (returning height/diameter/sum up to the parent).

---

### 16. Backtracking — Pattern 10

- **Simple explanation:** Backtracking builds solutions incrementally using DFS and immediately undoes ("backtracks") a choice whenever it violates constraints or finishes exploring a branch.
- **Key details / Trade-offs:**
  - **When to use:** Generating all subsets, permutations, combinations, or solving constraint puzzles (N-Queens, Sudoku, Word Search) where greedy/DP cannot enumerate all valid configurations.
  - **Complexity:** Exponential/factorial—typically `O(2^n)` for subsets or `O(n!)` for permutations, with `O(n)` recursion stack space.
  - **Template:**
    ```java
    void backtrack(int[] nums, int index) {
        if (index == nums.length) {
            recordSolution();
            return;
        }
        for (int i = index; i < nums.length; i++) {
            if (isValid(nums, i)) {
                // make choice
                backtrack(nums, i + 1);
                // undo choice (backtrack)
            }
        }
    }
    ```
  - **Common Interview Problems (Q35–Q39):**
    - **Q35.** N-Queens (LC 51)
    - **Q36.** Sudoku Solver (LC 37)
    - **Q37.** Word Search (LC 79 / 212)
    - **Q38.** Combination Sum (LC 39 / 40 / 77)
    - **Q39.** Permutations (LC 46 / 47 / 60)
  - **Additional Practice (LC / GFG):** Subsets I & II (LC 78, 90), Palindrome Partitioning (LC 131), Generate Parentheses (LC 22), Letter Combinations of a Phone Number (LC 17), Robot Room Cleaner (LC 489).
- **Interview tip:** Sort the input first when handling duplicates (e.g., `Subsets II`, `Combination Sum II`), and skip `if (i > start && nums[i] == nums[i - 1]) continue;` to prune duplicate branches cleanly.

---

## 🔴 Level 3: Hard — System Design, Scale & Production

### 17. BFS (Breadth-First Search) — Pattern 8

- **Simple explanation:** BFS explores a graph or tree level by level using a FIFO queue, guaranteeing the shortest path (minimum number of edges) in any unweighted graph.
- **Key details / Trade-offs:**
  - **When to use:** Shortest path in unweighted graphs/grids, multi-source spreading (e.g., Rotting Oranges), level-order tree traversal, and bipartite graph checking.
  - **Complexity:** `O(V + E)` time, `O(V)` space for the queue and `visited` set/array.
  - **Template:**
    ```java
    void bfs(int start) {
        Queue<Integer> queue = new LinkedList<>();
        boolean[] visited = new boolean[n];
        queue.add(start);
        visited[start] = true;
        while (!queue.isEmpty()) {
            int node = queue.poll();
            for (int neighbor : adj[node]) {
                if (!visited[neighbor]) {
                    visited[neighbor] = true;
                    queue.add(neighbor);
                }
            }
        }
    }
    ```
  - **Common Interview Problems (Q30–Q34):**
    - **Q30.** Shortest Path in Unweighted Graph (GFG)
    - **Q31.** Binary Tree Level Order Traversal (LC 102)
    - **Q32.** All Nodes Distance K in Binary Tree (LC 863)
    - **Q33.** Find if Path Exists in Graph (LC 1971)
    - **Q34.** Is Graph Bipartite? (LC 785)
  - **Additional Practice (LC / GFG):** Number of Islands (LC 200), Clone Graph (LC 133), Max Area of Island (LC 695), Rotting Oranges (LC 994), Word Ladder (LC 127).
- **Interview tip:** Always mark nodes as `visited` **at enqueue time** (not when polling from the queue), or duplicate nodes will flood the queue and cause Memory Limit / Time Limit Exceeded.

---

### 18. DFS (Depth-First Search) — Pattern 9

- **Simple explanation:** DFS explores as deep as possible along each branch before backtracking, using recursion or an explicit stack to map connected components, detect cycles, and traverse all paths.
- **Key details / Trade-offs:**
  - **When to use:** Flood-fill / connected components on grids or graphs, cycle detection in directed/undirected graphs, and exploring all paths.
  - **Complexity:** `O(V + E)` time, `O(V)` space (recursion stack + visited array).
  - **Template:**
    ```cpp
    void dfs(int node, vector<bool>& visited, vector<vector<int>>& adj) {
        visited[node] = true;
        for (int neighbor : adj[node]) {
            if (!visited[neighbor]) {
                dfs(neighbor, visited, adj);
            }
        }
    }
    ```
  - **Common Interview Problems (Q40–Q44):**
    - **Q40.** Find if Path Exists Between Two Nodes
    - **Q41.** Detect Cycle in a Graph (Undirected / Directed, GFG)
    - **Q42.** Find All Connected Components (LC 547 / 200)
    - **Q43.** Solve Puzzles (N-Queens, Sudoku)
    - **Q44.** Generate All Permutations / Combinations
  - **Additional Practice (LC / GFG):** Surrounded Regions (LC 130), Find Eventual Safe States (LC 802), Clone Graph (LC 133), Max Area of Island (LC 695).
- **Interview tip:** For cycle detection in a **directed** graph using DFS, track 3 states (`0 = unvisited`, `1 = visiting / in current path`, `2 = visited`)—a cycle exists only if you hit a `visiting` (`1`) node.

---

### 19. Graph Patterns & Shortest Paths — Pattern 16

- **Simple explanation:** Weighted and complex graph problems model entities as vertices and relationships as edges, using Dijkstra's (non-negative weights), Bellman-Ford (negative weights), or Prim's/Kruskal's (Minimum Spanning Tree) to optimize paths or connectivity.
- **Key details / Trade-offs:**
  - **When to use:** Weighted shortest paths, network delay, minimum-effort grid paths, K-stop flight constraints, and minimum-cost network wiring (MST).
  - **Complexity:** Dijkstra: `O((V + E) log V)` with min-heap; Bellman-Ford: `O(V * E)`; Prim's MST: `O((V + E) log V)`.
  - **Template (Target-Seeking BFS):**
    ```java
    boolean bfs(int start, int target) {
        Queue<Integer> queue = new LinkedList<>();
        boolean[] visited = new boolean[n];
        queue.add(start);
        visited[start] = true;
        while (!queue.isEmpty()) {
            int node = queue.poll();
            if (node == target) return true;
            for (int nei : adj[node]) {
                if (!visited[nei]) {
                    visited[nei] = true;
                    queue.add(nei);
                }
            }
        }
        return false;
    }
    ```
  - **Common Interview Problems (Q48–Q52):**
    - **Q48.** Shortest Path in Unweighted Graph
    - **Q49.** Connected Components (LC 547)
    - **Q50.** Detect Cycle (BFS / DFS)
    - **Q51.** Bipartite Graph Check (LC 785)
    - **Q52.** Number of Islands — Grid as Graph (LC 200)
  - **Additional Practice (LC / GFG):** Adjacency List Representation (GFG), Network Delay Time (LC 743), Cheapest Flights Within K Stops (LC 787), Find the City With the Smallest Number of Neighbors (LC 1334), Path With Minimum Effort (LC 1631), Swim in Rising Water (LC 778), Dijkstra / Bellman-Ford / Prim MST (GFG).
- **Interview tip:** Know when Dijkstra fails: if edges can have **negative weights**, Dijkstra gives wrong answers and you must use Bellman-Ford (or BFS/DP if bounded by `K` stops like LC 787).

---

### 20. Topological Sort — Pattern 17

- **Simple explanation:** Topological Sort produces a linear ordering of vertices in a Directed Acyclic Graph (DAG) such that for every directed edge `u -> v`, `u` appears before `v`.
- **Key details / Trade-offs:**
  - **When to use:** Course prerequisites, build/package dependency resolution, task scheduling with dependencies, and cycle detection in directed graphs (if sorted output length `< V`, a cycle exists).
  - **Complexity:** `O(V + E)` time, `O(V + E)` space for adjacency list, in-degree array, and queue.
  - **Template (Kahn's Algorithm — BFS):**
    ```cpp
    vector<int> topoSort(int V, vector<vector<int>>& adj) {
        vector<int> inDegree(V, 0);
        for (int u = 0; u < V; u++)
            for (int v : adj[u]) inDegree[v]++;
        queue<int> q;
        for (int i = 0; i < V; i++)
            if (inDegree[i] == 0) q.push(i);
        vector<int> ans;
        while (!q.empty()) {
            int u = q.front(); q.pop();
            ans.push_back(u);
            for (int v : adj[u])
                if (--inDegree[v] == 0) q.push(v);
        }
        return ans; // if ans.size() < V, graph has a cycle
    }
    ```
  - **Common Interview Problems (Q45–Q47):**
    - **Q45.** Course Schedule I & II (LC 207, 210)
    - **Q46.** Alien Dictionary (LC 269)
    - **Q47.** Parallel Courses III / Minimum Time to Finish All Tasks (LC 2050)
- **Interview tip:** Prefer **Kahn's Algorithm (BFS)** in interviews because it naturally detects cycles (`ans.size() != V`) and extends cleanly to level-by-level / parallel-time DP (like LC 2050).

---

### 21. Union Find (Disjoint Set Union) — Pattern 18

- **Simple explanation:** Union Find tracks disjoint sets of elements and supports near-`O(1)` (`O(α(n))`) `find` (with path compression) and `union` (by rank/size) operations to test dynamic connectivity.
- **Key details / Trade-offs:**
  - **When to use:** Dynamic graph connectivity, counting connected components as edges are added, detecting cycles in undirected graphs, and Kruskal's MST.
  - **Trade-offs:** `O(α(n))` amortized per operation (~constant), `O(V)` space. Simpler than DFS/BFS when edges arrive dynamically.
  - **Practice Problems (LC / GFG):** Number of Provinces (LC 547), Redundant Connection (LC 684), Number of Operations to Make Network Connected (LC 1319).
- **Interview tip:** Always implement both **path compression** in `find()` and **union by rank/size** in `union()`—without both, worst-case operations degrade to `O(n)`.

---

### 22. Dynamic Programming — Pattern 15

- **Simple explanation:** Dynamic Programming (DP) solves optimization and counting problems with overlapping subproblems and optimal substructure by caching results top-down (memoization) or building them bottom-up (tabulation).
- **Key details / Trade-offs:**
  - **When to use:** Counting ways, min/max cost, longest/shortest subsequences, 0/1 or unbounded knapsack, grid paths, interval DP, and bitmask DP on small `n` (`n <= 20`).
  - **Trade-offs:** Reduces exponential `O(2^n)` recursion to polynomial `O(states * transitions)` time; space can often be optimized from `O(n^2)` to `O(n)` using rolling arrays.
  - **Practice Problems (LC / GFG):**
    - *1D DP:* Climbing Stairs (LC 70), House Robber (LC 198), Coin Change (LC 322), Buy/Sell Stock I–IV (LC 121, 122, 123, 188).
    - *2D / Grid DP:* Unique Paths (LC 62), Minimum Path Sum (LC 64), Edit Distance (LC 72).
    - *Knapsack:* Partition Equal Subset Sum (LC 416), Target Sum (LC 494), Ones and Zeroes (LC 474), 0/1 Knapsack & Subset Sum (GFG).
    - *Sequence DP:* Longest Increasing Subsequence (LC 300), Longest Common Subsequence (LC 1143), Longest Palindromic Subsequence (LC 516).
    - *Interval DP:* Burst Balloons (LC 312), Minimum Score Triangulation (LC 1039), Guess Number Higher or Lower II (LC 375), Minimum Cost to Cut a Stick (LC 1547).
    - *Bitmask DP:* Shortest Path Visiting All Nodes (LC 847), Beautiful Arrangement (LC 526), Minimum Number of Work Sessions (LC 1986).
- **Interview tip:** Always define your **DP state** in one clear English sentence (e.g., `dp[i][w]` = max value using first `i` items with capacity `w`) before writing a single line of recurrence code.

---

### 23. Trie (Prefix Tree) — Pattern 19

- **Simple explanation:** A Trie stores strings character-by-character along tree edges, enabling `O(L)` prefix search, insertion, and autocomplete independent of the total number of stored words `N`.
- **Key details / Trade-offs:**
  - **When to use:** Autocomplete / prefix matching, multi-word grid search (Word Search II), dictionary with wildcards, and maximum XOR pairs (using a binary 0/1 bit-trie).
  - **Trade-offs:** `O(L)` lookup/insert time (where `L` is word length), but `O(N * L * alphabet_size)` memory; use a HashMap for children instead of a fixed `26`-element array if the alphabet is sparse.
  - **Practice Problems (LC / GFG):** Implement Trie (LC 208), Word Search II (LC 212), Maximum XOR of Two Numbers in an Array (LC 421).
- **Interview tip:** Pair a Trie with DFS/backtracking on grids (like Word Search II) so you can prune invalid prefixes immediately instead of scanning the entire word list per cell.

---

### 24. Bit Manipulation

- **Simple explanation:** Bit manipulation operates directly on binary representations using `&`, `|`, `^`, `~`, and bit shifts (`<<`, `>>`) for `O(1)` flags, parity checks, and space-free arithmetic.
- **Key details / Trade-offs:**
  - **When to use:** Finding unique/missing numbers (`a ^ a = 0`, `a ^ 0 = a`), counting set bits (`n & (n - 1)` clears the lowest set bit), subset enumeration (`0` to `2^n - 1`), and arithmetic without `+`/`-`.
  - **Complexity:** `O(1)` or `O(log n)` (number of bits, typically 32/64), `O(1)` space.
  - **Practice Problems (LC / GFG):** Single Number (LC 136), Number of 1 Bits (LC 191), Counting Bits (LC 338), Missing Number (LC 268), Sum of Two Integers (LC 371).
- **Interview tip:** Memorize `n & (n - 1)` (clears the rightmost `1` bit) and `n & -n` (isolates the rightmost `1` bit)—they unlock almost every bit-counting and Fenwick Tree problem.

---

### 25. Range Structures: Segment Tree & Fenwick Tree (BIT)

- **Simple explanation:** Segment Trees and Fenwick Trees (Binary Indexed Trees) support both **point/range updates** and **range aggregate queries** (sum, min, max) in `O(log n)` time on mutable arrays.
- **Key details / Trade-offs:**
  - **When to use:** Dynamic range sum/min/max queries with updates (where static Prefix Sum would take `O(n)` per update), 2D mutable range sums, and counting inversions / range sums.
  - **Trade-offs:** Fenwick Tree is simpler to code and uses `O(n)` space, but only handles invertible operations (like sum/XOR); Segment Tree uses `O(4n)` space and handles any associative operation (min, max, GCD) plus lazy propagation for range updates.
  - **Complexity:** `O(n)` build, `O(log n)` update, `O(log n)` query.
  - **Practice Problems (LC / GFG):**
    - *Segment Tree:* Range Sum Query — Mutable (LC 307), Count of Smaller Numbers After Self (LC 315), Reverse Pairs (LC 493).
    - *Fenwick Tree (BIT):* Range Sum Query — Mutable (LC 307), Range Sum Query 2D — Mutable (LC 308), Count of Range Sum (LC 327).
- **Interview tip:** In interviews, reach for a **Fenwick Tree** first for mutable prefix/range sums (15 lines of code), and reserve **Segment Trees** for range min/max or lazy range updates.
