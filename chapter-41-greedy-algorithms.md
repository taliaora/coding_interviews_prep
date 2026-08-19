# Chapter 41 — Greedy Algorithms

**Contents**

1. [Interview Replay 1 — Disproving a greedy approach with a counterexample](#interview-replay-1)
2. [Whiteboard notes — Intersection of Three Sorted Arrays](#whiteboard-notes)
3. [Problem Set 1](#problem-set-1)

---

<a name="interview-replay-1"></a>

## 1. Interview Replay 1 — Disproving a greedy approach with a counterexample

| | |
|---|---|
| **The question** | Given a positive integer `n`, return the minimum number of steps to get to 1, where at each step you can (a) subtract 1, (b) divide by 2 if evenly divisible, or (c) divide by 3 if evenly divisible. |
| **The candidate** | 3 years experience |
| **The interviewer** | Senior Software Engineer at Microsoft |
| **What you'll see** | The candidate suggests an intuitive, greedy approach. They then find a counterexample that forces them to change tack. |
| **Outcome** | The candidate got the job at a FAANG+ company. |

### 1.1 The problem

Write a function that accepts a positive integer and returns the minimum number of operations needed to reduce it to 1. The permitted operations are:

- Subtract 1
- Divide by 2, if the number is divisible by 2
- Divide by 3, if the number is divisible by 3

### 1.2 The key moment — why greedy fails here

The intuitive greedy rule is *"always take the biggest reduction available: divide by 3 if you can, otherwise divide by 2, otherwise subtract 1."* It feels right, and it is wrong.

**Counterexample: `n = 10`**

| Strategy | Path | Steps |
|---|---|---|
| Greedy (divide whenever possible) | 10 → 5 → 4 → 2 → 1 | **4** |
| Optimal | 10 → 9 → 3 → 1 | **3** |

The optimal path begins by *subtracting* 1 — the seemingly weakest move — because it buys access to a much stronger move on the next turn. A locally optimal choice is not globally optimal, so greedy is out and we need to explore all branches.

> **Coaching point:** the reusable skill here is not the answer, it's the habit. Before committing to a greedy rule, spend thirty seconds hunting for a small counterexample. Saying *"let me sanity-check this on a few values first"* out loud is exactly what the interviewer wants to hear.

For contrast, `n = 9` **is** solved correctly by greedy: 9 → 3 → 1, two steps. Testing only 9 would have hidden the bug — another reason to test several values, not just one.

### 1.3 Candidate's approach

```
Base case:      num === 1 → record the count
Recursive case: recurse on each valid reduction

Brute force   Time: O(3^n) (loose upper bound — branching factor ≤ 3)
              Space: O(n)  (recursion depth; the subtract-1 chain is n deep)

With memo     Time:  O(n)
              Space: O(n)
```

### 1.4 Solution — JavaScript (brute force, as written in the interview)

```js
let minCount = Infinity;
let memo = {};

function countOperationsToOne(num) {
  generateReductions(num, 0);
  return minCount;
}

function generateReductions(num, count) {
  if (num === 1) {
    minCount = Math.min(count, minCount);
    return;
  }

  if (num % 3 === 0) {
    let numCopy = num;
    let countCopy = count;
    numCopy /= 3;
    countCopy++;
    generateReductions(numCopy, countCopy);
  }

  if (num % 2 === 0) {
    let numCopy = num;
    let countCopy = count;
    numCopy /= 2;
    countCopy++;
    generateReductions(numCopy, countCopy);
  }

  if (num > 2) {
    generateReductions(num - 1, count + 1);
  }
}

console.log(countOperationsToOne(10)); // 3
console.log(countOperationsToOne(9));  //  2
```

#### Two bugs worth spotting in the above

1. **`minCount` is never reset.** It's a module-level global, so the second call is polluted by the first. `10` then `9` happens to print `3` then `2` and look correct; reverse the order and `countOperationsToOne(10)` returns `2`. Either reset it at the top of `countOperationsToOne`, or — better — have the recursion *return* a value instead of mutating shared state.
2. **`memo` is declared but never used.** The stated `O(n)` memoised complexity isn't actually achieved by this code; it still runs the full exponential search.

A version that fixes both:

```js
function countOperationsToOne(num, memo = new Map()) {
  if (num <= 1) return 0;
  if (memo.has(num)) return memo.get(num);

  let best = 1 + countOperationsToOne(num - 1, memo);
  if (num % 2 === 0) best = Math.min(best, 1 + countOperationsToOne(num / 2, memo));
  if (num % 3 === 0) best = Math.min(best, 1 + countOperationsToOne(num / 3, memo));

  memo.set(num, best);
  return best;
}
```

### 1.5 Solution — C++ (all three variants)

**Naive recursion**

```cpp
int MinStepsTo1(int n)
{
    if (n <= 1)
        return 0;

    int minSub1 = 1 + MinStepsTo1(n - 1);
    int minDiv2 = (((n & 0x1) == 0) ? (1 + MinStepsTo1(n / 2)) : INT_MAX);
    int minDiv3 = (((n % 3) == 0) ? (1 + MinStepsTo1(n / 3)) : INT_MAX);

    return min(minSub1, min(minDiv2, minDiv3));
}
```

**Top-down with memoisation**

```cpp
int MinStepsTo1TopDownMemoize(int n, vector<int> &cache)
{
    if (n <= 1)
        return 0;

    if (cache[n] != -1)
        return cache[n];

    int minSub1 = 1 + MinStepsTo1TopDownMemoize(n - 1, cache);
    int minDiv2 = (((n & 0x1) == 0) ? (1 + MinStepsTo1TopDownMemoize(n / 2, cache)) : INT_MAX);
    int minDiv3 = (((n % 3) == 0) ? (1 + MinStepsTo1TopDownMemoize(n / 3, cache)) : INT_MAX);

    return cache[n] = min(minSub1, min(minDiv2, minDiv3));
}
```

**Bottom-up**

```cpp
int MinStepsTo1BottomUp(int n)
{
    vector<int> cache(n + 1, -1);
    cache[0] = cache[1] = 0;
    cache[2] = 1;

    for (int ii = 3; ii <= n; ++ii)
    {
        int minSub1 = 1 + cache[ii - 1];
        int minDiv2 = (((ii & 0x1) == 0) ? (1 + cache[ii / 2]) : INT_MAX);
        int minDiv3 = (((ii % 3) == 0) ? (1 + cache[ii / 3]) : INT_MAX);

        cache[ii] = min(minSub1, min(minDiv2, minDiv3));
    }

    return cache[n];
}
```

**Driver / timing harness**

```cpp
void DoMinStepsTo1()
{
    int n = 0;
    cout << "MinStepsTo1 to " << n << ": " << MinStepsTo1(n) << endl;

    n = 1;
    cout << "MinStepsTo1 to " << n << ": " << MinStepsTo1(n) << endl;

    n = 2;
    cout << "MinStepsTo1 to " << n << ": " << MinStepsTo1(n) << endl;

    n = 10; // 10 -> 9 -> 3 -> 1
    cout << "MinStepsTo1 to " << n << ": " << MinStepsTo1(n) << endl;

    n = 5;  // 5 -> 4 -> 2 -> 1
    cout << "MinStepsTo1 to " << n << ": " << MinStepsTo1(n) << endl;

    n = 1500;
    vector<int> cache(n + 1, -1);

    // Top-down / memoisation
    clock_t start = clock();
    cout << "MinStepsTo1TopDownMemoize to " << n << ": "
         << MinStepsTo1TopDownMemoize(n, cache) << ". ";
    clock_t end = clock();
    cout << "Time taken: " << end - start << endl;

    // Bottom-up
    start = clock();
    cout << "MinStepsTo1BottomUp to " << n << ": "
         << MinStepsTo1BottomUp(n) << ". ";
    end = clock();
    cout << "Time taken: " << end - start << endl;

    // Naive solution
    start = clock();
    cout << "MinStepsTo1 to " << n << ": " << MinStepsTo1(n) << endl << ". ";
    end = clock();
    cout << "Time taken: " << end - start << endl;
}
```

> **Heads-up on the harness:** the final naive call with `n = 1500` explores roughly 1.2 × 10¹¹ leaf calls. It will finish eventually, but expect to sit there for a very long time — comment it out or drop `n` to about 40 if you want to run this. The answer, for reference, is **10 steps**.

### 1.6 Solution — Python (all three variants)

**Naive recursion** — included only to show the shape of the recursion; don't run it on large inputs.

```python
def min_steps_naive(n: int) -> int:
    if n <= 1:
        return 0

    best = 1 + min_steps_naive(n - 1)
    if n % 2 == 0:
        best = min(best, 1 + min_steps_naive(n // 2))
    if n % 3 == 0:
        best = min(best, 1 + min_steps_naive(n // 3))

    return best
```

**Top-down with memoisation** — explicit cache, so you can talk the interviewer through it.

```python
def min_steps_memo(n: int, cache: dict | None = None) -> int:
    if cache is None:
        cache = {}
    if n <= 1:
        return 0
    if n in cache:
        return cache[n]

    best = 1 + min_steps_memo(n - 1, cache)
    if n % 2 == 0:
        best = min(best, 1 + min_steps_memo(n // 2, cache))
    if n % 3 == 0:
        best = min(best, 1 + min_steps_memo(n // 3, cache))

    cache[n] = best
    return best
```

The same thing with the memoisation handed to the standard library:

```python
from functools import lru_cache


@lru_cache(maxsize=None)
def min_steps_cached(n: int) -> int:
    if n <= 1:
        return 0

    best = 1 + min_steps_cached(n - 1)
    if n % 2 == 0:
        best = min(best, 1 + min_steps_cached(n // 2))
    if n % 3 == 0:
        best = min(best, 1 + min_steps_cached(n // 3))

    return best
```

> **Python-specific trap:** both top-down versions recurse `n` deep via the subtract-1 chain, and Python's default recursion limit is 1000. `min_steps_memo(1500)` raises `RecursionError` — memoisation fixes the *time* complexity but does nothing for stack depth. Mention this if you write top-down in Python; it's a detail interviewers notice. (`sys.setrecursionlimit` is a patch, not a fix.)

**Bottom-up DP** — the version to submit. No recursion, so no depth limit.

```python
def min_steps(n: int) -> int:
    if n <= 1:
        return 0

    cache = [0] * (n + 1)
    for i in range(2, n + 1):
        best = 1 + cache[i - 1]
        if i % 2 == 0:
            best = min(best, 1 + cache[i // 2])
        if i % 3 == 0:
            best = min(best, 1 + cache[i // 3])
        cache[i] = best

    return cache[n]
```

**Optional extension** — reconstructing the path, not just the count. A common follow-up question:

```python
def min_steps_path(n: int) -> list[int]:
    if n <= 1:
        return [n]

    cache = [0] * (n + 1)
    choice = [0] * (n + 1)

    for i in range(2, n + 1):
        best, prev = 1 + cache[i - 1], i - 1
        if i % 2 == 0 and 1 + cache[i // 2] < best:
            best, prev = 1 + cache[i // 2], i // 2
        if i % 3 == 0 and 1 + cache[i // 3] < best:
            best, prev = 1 + cache[i // 3], i // 3
        cache[i], choice[i] = best, prev

    path = [n]
    while n > 1:
        n = choice[n]
        path.append(n)

    return path
```

```python
>>> min_steps(10), min_steps_path(10)
(3, [10, 9, 3, 1])
>>> min_steps(9), min_steps_path(9)
(2, [9, 3, 1])
>>> min_steps(1500)
10
```

Note `min_steps_path(10)` returning `[10, 9, 3, 1]` — the table lookup independently confirms the counterexample from §1.2.

### 1.7 Complexity summary

| Approach | Time | Space |
|---|---|---|
| Naive recursion | Exponential (`O(3^n)` as a loose bound) | O(n) — recursion depth |
| Top-down + memo | O(n) | O(n) cache + O(n) stack |
| Bottom-up DP | O(n) | O(n) |

Bottom-up is the one to reach for in an interview: same complexity as memoisation, no stack-depth risk, and it's the easiest to explain.

---

<a name="whiteboard-notes"></a>

## 2. Whiteboard notes — Intersection of Three Sorted Arrays

*Warm-up from the same session.*

**Given:** three integer arrays `a1`, `a2`, `a3`, each sorted in strictly ascending order.
**Return:** a list containing the intersection of all three arrays.

```
a1 = [1, 2, 3, 4, 5]
a2 = [2, 6, 8, 10]
a3 = [2, 10, 12, 23, 50]

Output: [2]
```

### Approaches considered

| # | Approach | Time | Space |
|---|---|---|---|
| 1 | Iterate the shortest array; for each element, scan the other two | O(m·(n + p)) | O(1) |
| 2 | Same, but binary search the other two | O(m·(log n + log p)) | O(1) |
| 3 | Hash the two longer arrays, then iterate the shortest | O(m + n + p) | O(n + p) |
| 4 | **Three-pointer sweep** — advance whichever pointer holds the smallest value; when all three match, record it | O(m + n + p) | O(1) |

A variation on #4: find the intersection of two arrays with the standard two-pointer technique, then intersect that result with the third.

**Take-away:** the three-pointer sweep is the answer to give — linear time *and* constant extra space, because the inputs are already sorted. The hash approach matches it on time but pays for it in space, which is wasted when sorting is handed to you for free.

---

<a name="problem-set-1"></a>

## 3. Problem Set 1 — Greedy

### Problem 41.1 — Most Non-Overlapping Intervals

Given a list `intervals`, where each element is a pair of integers `[l, r]` with `l ≤ r` representing an interval (both endpoints included), return the largest number of non-overlapping intervals.

**Example 1**

```
intervals = [[2, 3], [1, 4], [2, 3], [3, 6], [8, 9]]
Output: 2
```

For instance, `[2, 3]` and `[8, 9]` don't overlap. We can't add `[3, 6]` because it overlaps with `[2, 3]` at value 3.

**Example 2**

```
intervals = [[1, 2], [2, 3], [3, 4]]
Output: 2
```

**Example 3**

```
intervals = [[1, 10], [8, 9], [2, 3]]
Output: 2
```

**Constraints**

```
0 ≤ intervals.length ≤ 10^5
intervals[i].length = 2
0 ≤ intervals[i][j] ≤ 10^9
```

---

### Problem 41.2 — Time Traveler

You are a time traveler stuck in the past, trying to reach a point in the future. In addition to letting time pass naturally, you can use an emergency system to jump forward — but there are constraints:

- **Jumping points** — the emergency system can only jump to the next year specified in a sorted list, `jumping_points`.
- **Jumps** — you have a limited number of jumps, `k`, each of which moves you instantly forward to the next jumping point of your choice. Once you're out of jumps, you must live through the remaining years naturally.
- **Maximum aging** — you want to avoid aging more than a limit, `max_aging`, which is the total number of years you live naturally during the journey.

You start at the first year in `jumping_points`, and your goal is to reach the last year in the list. You may use any mix of:

- jumping to the next jumping point instantaneously (up to `k` jumps)
- letting time pass naturally

Return whether you can reach the final jumping point without exceeding `max_aging`.

**Example 1**

```
jumping_points = [2020, 2024]
k = 0
max_aging = 3

Output: false
```

We have no jumps, and aging naturally from 2020 to 2024 would take 4 years.

**Example 2**

```
jumping_points = [2020, 2024]
k = 1
max_aging = 1

Output: true
```

We can use the jump to go from 2020 to 2024, reaching 2024 in 0 years.

**Example 3**

```
jumping_points = [1803, 1861, 1863, 1865, 1920, 1929, 1941, 1964, 2001, 2021]
k = 4
max_aging = 45

Output: true
```

We start at 1803. We use our first jump to get to 1861. We let time flow naturally for four years, carrying us to 1865. We use our second jump to fast-forward to 1920. We bide our time until 1941. The third jump takes us to 1964, and we jump again immediately to 2001. Out of jumps, we endure the final stretch of 20 long years. In total we have aged 4 + 9 + 12 + 20 = 45 years — the maximum we could afford.
