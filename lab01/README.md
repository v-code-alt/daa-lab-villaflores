# Laboratory Activity No. 1: Lab Setup and Your First Algorithms

**Name:** Villaflores, Joellen T.
**Section:** 9409-AY226
**Course:** BSCS 2206L · Design and Analysis of Algorithms · Laboratory

Files in this folder: `lab01_villaflores.ipynb`, `judge.png`, `README.md`

## Setup checkpoints

- **Part 1:** Python version printed by the setup test: `3.13.18`
- **Part 2:** Repository: https://github.com/v-code-alt/daa-lab-villaflores
- **Part 3:** Platform and username: HackerRank, villafloresjoel1 (screenshot in `judge.png`)

## Part 4: FindMax

### 4.1 Test results for `find_max_v1`

| Test | Input | find_max_v1 returns | Correct answer | Pass? |
|---|---|---|---|---|
| 1. Normal | [4, 9, 2, 7] | 9 | 9 | Yes |
| 2. Negatives | [-5, -2, -9] | 0 | -2 | No |
| 3. One item | [5] | 5 | 5 | Yes |
| 4. All the same | [3, 3, 3] | 3 | 3 | Yes |
| 5. Sorted backwards | [4, 3, 2, 1] | 4 | 4 | Yes |
| 6. Empty list | [] | 0 | Error | No |

### 4.2 Explain the bug

The negatives and empty list tests failed.

The negatives list failed because the max value in the list is -2 but the output was 0. This is because the starting value is 0 and -2 is below 0.

The empty list also failed because the output should be an "Error" since there is no value in the list given.

### 4.3 Fix

`find_max(A)` starts from `A[0]` instead of 0, and raises a clear error for an empty list:

```python
def find_max(A):
    # An empty list has no maximum, so raise a clear error
    # BEFORE touching A[0] (which would crash with IndexError).
    if len(A) == 0:
        raise ValueError("find_max() needs at least one item")

    max_val = A[0]                   # start with a real item from the list

    # Index 0 is already in max_val, so start checking at index 1.
    for i in range(1, len(A)):
        if A[i] > max_val:           # found something bigger? update it
            max_val = A[i]

    return max_val
```

### 4.4 Retest

All 6 tests pass with `assert` statements, and the empty list raises `ValueError: find_max() needs at least one item`. I also added extra cases (max at the first or last position, a negative max that is not first, and mixed ints and floats), and all passed.

## Part 5: Linear vs. binary search

### 5.3 Worst-case checks (search for key = n)

| n (list size) | Linear search checks | Binary search checks | Linear ÷ binary |
|---|---|---|---|
| 10 | 10 | 4 | 2.5 |
| 100 | 100 | 7 | 14.3 |
| 1,000 | 1,000 | 10 | 100 |
| 10,000 | 10,000 | 14 | 714.3 |
| 100,000 | 100,000 | 17 | 5,882.4 |
| 1,000,000 | 1,000,000 | 20 | 50,000 |

### 5.4 Questions

1. **When n becomes 10 times bigger, what happens to the linear search count? What about binary search?**
   When n becomes 10 times bigger, linear search does 10 times more checks. Binary search only adds about 3 more checks each time (4 → 7 → 10 → 14 → 17 → 20).

2. **The lecture said binary search needs about 20 checks for 1,000,000 names. Does your table agree?**
   Yes. For 1,000,000 items, binary search made 20 checks, which matches the lecture's 20 checks for 1,000,000 names.

3. **Binary search is much faster. Why can't we always use it?**
   Binary search only works on a sorted list. If the list is not sorted then we would have to sort it first, which takes longer than one linear search.

## Part 6: Time it (n = 1,000,000)

| | Run 1 | Run 2 | Run 3 |
|---|---|---|---|
| Linear search time (s) | 0.078409 | 0.149737 | 0.101933 |
| Binary search time (s) | 0.000082 | 0.000143 | 0.000093 |

### 6.1 Questions

1. **Are the times exactly the same each run? Why or why not?**
   No. The times changed every run. The computer runs other tasks in the background which affects the speed.

2. **Compare your times with a classmate's. Are they the same? What does this tell you about using a stopwatch to compare algorithms?**
   No, our times were different. Each computer has a different speed and workload. I think using a stopwatch to compare algorithms is not reliable.

## Part 7: AI code review

| Review step | What I found |
|---|---|
| 1. Read it: can I explain every line? | Yes. It raises an error for an empty list, starts with the first number, loops through the rest, and updates the largest when it finds a bigger one. |
| 2. Check the properties: is every step clear? Does it always stop? | Every step is clear, and it always stops because the loop ends after the last item. |
| 3. Try the edge cases from Part 4: which pass, which fail? | All 6 pass. The empty list raises a ValueError. |
| 4. Count the steps: about how many comparisons for n items? | About n-1 comparisons for n items. |

**Did the AI's code have any problems? If it used Python's built-in max(), explain what it does with an empty list.**
No problems. It passed all six cases. It did not use max(). When given an empty list, max([]) raises ValueError.

## Reflection

1. **Which part of today's lab was the hardest? What did you do when you got stuck?**
   Binary search was the hardest, especially moving low and high. When I got stuck, I traced a small list by hand.

2. **In your own words, why do we count steps instead of only timing our programs?**
   Timing a program can change every time, because it depends on the computer and what else is running. My own times were different each run. Counting steps gives the same answer every time, and it shows how much the work grows when the list gets bigger. That's why I think counting steps is a better way to compare algorithms.
