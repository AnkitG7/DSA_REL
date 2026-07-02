# 25 Simple DSA Questions for Python Backend Interviews

Theory + clean code for each. Time/Space complexity noted for every solution.

---

## 1. Reverse a String

**Theory:** Strings are immutable in Python, so reversal creates a new string. Slicing `[::-1]` is the idiomatic way; a manual loop shows you understand two-pointer technique.

```python
def reverse_string(s: str) -> str:
    return s[::-1]

# Manual (two-pointer) version - interviewers often want this
def reverse_string_manual(s: str) -> str:
    chars = list(s)
    left, right = 0, len(chars) - 1
    while left < right:
        chars[left], chars[right] = chars[right], chars[left]
        left += 1
        right -= 1
    return "".join(chars)
```
**Time:** O(n) | **Space:** O(n)

---

## 2. Reverse a List

**Theory:** Same two-pointer idea, but lists are mutable so you can reverse in place.

```python
def reverse_list(arr: list) -> list:
    left, right = 0, len(arr) - 1
    while left < right:
        arr[left], arr[right] = arr[right], arr[left]
        left += 1
        right -= 1
    return arr
```
**Time:** O(n) | **Space:** O(1) (in-place)

---

## 3. Check if a String is a Palindrome

**Theory:** A palindrome reads the same forward and backward. Compare string to its reverse, or use two pointers converging from both ends.

```python
def is_palindrome(s: str) -> bool:
    s = s.lower().replace(" ", "")
    left, right = 0, len(s) - 1
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
    return True
```
**Time:** O(n) | **Space:** O(1)

---

## 4. Find the Largest Element in an Array

**Theory:** Track a running maximum while traversing once. Avoid `sort()` (O(n log n)) when O(n) is possible.

```python
def find_largest(arr: list):
    largest = arr[0]
    for num in arr[1:]:
        if num > largest:
            largest = num
    return largest
```
**Time:** O(n) | **Space:** O(1)

---

## 5. Find the Smallest Element in an Array

```python
def find_smallest(arr: list):
    smallest = arr[0]
    for num in arr[1:]:
        if num < smallest:
            smallest = num
    return smallest
```
**Time:** O(n) | **Space:** O(1)

---

## 6. Find the Second Largest Element

**Theory:** Keep two trackers: `largest` and `second_largest`. Update both while scanning — don't sort (O(n log n)) when O(n) works.

```python
def second_largest(arr: list):
    first = second = float('-inf')
    for num in arr:
        if num > first:
            second = first
            first = num
        elif first > num > second:
            second = num
    return second if second != float('-inf') else None
```
**Time:** O(n) | **Space:** O(1)

---

## 7. Find Maximum and Minimum in One Traversal

**Theory:** Instead of two separate loops (2n comparisons), update both min and max in a single pass.

```python
def find_min_max(arr: list):
    mn = mx = arr[0]
    for num in arr[1:]:
        if num < mn:
            mn = num
        elif num > mx:
            mx = num
    return mn, mx
```
**Time:** O(n) | **Space:** O(1)

---

## 8. Find the Sum of All Array Elements

```python
def array_sum(arr: list):
    total = 0
    for num in arr:
        total += num
    return total

# Pythonic: sum(arr)
```
**Time:** O(n) | **Space:** O(1)

---

## 9. Find the Average of Array Elements

```python
def array_average(arr: list) -> float:
    if not arr:
        return 0
    return sum(arr) / len(arr)
```
**Time:** O(n) | **Space:** O(1)

---

## 10. Remove Duplicates from a List

**Theory:** A `set` removes duplicates but loses order. Use `dict.fromkeys()` (Python 3.7+) to remove duplicates while preserving insertion order.

```python
def remove_duplicates(arr: list) -> list:
    return list(dict.fromkeys(arr))

# Without order preservation:
def remove_duplicates_set(arr: list) -> list:
    return list(set(arr))
```
**Time:** O(n) | **Space:** O(n)

---

## 11. Find Duplicate Elements in a List

**Theory:** Use a `set` to track seen elements; if an element is already in the set, it's a duplicate.

```python
def find_duplicates(arr: list) -> list:
    seen = set()
    duplicates = set()
    for num in arr:
        if num in seen:
            duplicates.add(num)
        else:
            seen.add(num)
    return list(duplicates)
```
**Time:** O(n) | **Space:** O(n)

---

## 12. Count the Frequency of Each Element in a List

**Theory:** `collections.Counter` is the production-grade way; a manual dict shows fundamentals.

```python
from collections import Counter

def count_frequency(arr: list) -> dict:
    return dict(Counter(arr))

# Manual version
def count_frequency_manual(arr: list) -> dict:
    freq = {}
    for num in arr:
        freq[num] = freq.get(num, 0) + 1
    return freq
```
**Time:** O(n) | **Space:** O(n)

---

## 13. Count the Frequency of Each Character in a String

```python
from collections import Counter

def char_frequency(s: str) -> dict:
    return dict(Counter(s))
```
**Time:** O(n) | **Space:** O(n)

---

## 14. Find the First Non-Repeating Character

**Theory:** Two passes — first build a frequency map, then scan again in original order and return the first char with count 1. (Dicts preserve insertion order in Python 3.7+.)

```python
from collections import Counter

def first_non_repeating(s: str):
    freq = Counter(s)
    for ch in s:
        if freq[ch] == 1:
            return ch
    return None
```
**Time:** O(n) | **Space:** O(n)

---

## 15. Find the Missing Number in an Array

**Theory:** For an array containing `n` distinct numbers in range `[0, n]` with exactly one missing, use the Gauss sum formula: `n*(n+1)/2 - actual_sum`. XOR trick is an alternative that avoids overflow issues in other languages.

```python
def find_missing_number(arr: list, n: int) -> int:
    expected_sum = n * (n + 1) // 2
    actual_sum = sum(arr)
    return expected_sum - actual_sum

# XOR approach
def find_missing_number_xor(arr: list, n: int) -> int:
    xor_all = 0
    for i in range(n + 1):
        xor_all ^= i
    for num in arr:
        xor_all ^= num
    return xor_all
```
**Time:** O(n) | **Space:** O(1)

---

## 16. Move All Zeros to the End of an Array

**Theory:** Two-pointer / "write pointer" technique — maintain a pointer for the next non-zero position, shift non-zero elements forward, then fill the rest with zeros. Do this in-place for O(1) space.

```python
def move_zeros(arr: list) -> list:
    write_idx = 0
    for i in range(len(arr)):
        if arr[i] != 0:
            arr[write_idx], arr[i] = arr[i], arr[write_idx]
            write_idx += 1
    return arr
```
**Time:** O(n) | **Space:** O(1)

---

## 17. Merge Two Sorted Arrays

**Theory:** Classic two-pointer merge step from merge sort. Walk both arrays simultaneously, always picking the smaller current element.

```python
def merge_sorted_arrays(arr1: list, arr2: list) -> list:
    result = []
    i = j = 0
    while i < len(arr1) and j < len(arr2):
        if arr1[i] <= arr2[j]:
            result.append(arr1[i])
            i += 1
        else:
            result.append(arr2[j])
            j += 1
    result.extend(arr1[i:])
    result.extend(arr2[j:])
    return result
```
**Time:** O(n + m) | **Space:** O(n + m)

---

## 18. Linear Search

**Theory:** Scan every element until a match is found. Works on unsorted data; O(n) worst case.

```python
def linear_search(arr: list, target) -> int:
    for i, num in enumerate(arr):
        if num == target:
            return i
    return -1
```
**Time:** O(n) | **Space:** O(1)

---

## 19. Binary Search

**Theory:** Requires a **sorted** array. Repeatedly halve the search space by comparing the target to the middle element.

```python
def binary_search(arr: list, target) -> int:
    low, high = 0, len(arr) - 1
    while low <= high:
        mid = (low + high) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            low = mid + 1
        else:
            high = mid - 1
    return -1

# Recursive version
def binary_search_recursive(arr, target, low=0, high=None):
    if high is None:
        high = len(arr) - 1
    if low > high:
        return -1
    mid = (low + high) // 2
    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        return binary_search_recursive(arr, target, mid + 1, high)
    else:
        return binary_search_recursive(arr, target, low, mid - 1)
```
**Time:** O(log n) | **Space:** O(1) iterative, O(log n) recursive (call stack)

---

## 20. Bubble Sort

**Theory:** Repeatedly swap adjacent elements if they're in the wrong order. After each pass, the largest unsorted element "bubbles" to its correct position. Add an early-exit flag to optimize for nearly-sorted data.

```python
def bubble_sort(arr: list) -> list:
    n = len(arr)
    for i in range(n):
        swapped = False
        for j in range(0, n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True
        if not swapped:
            break
    return arr
```
**Time:** O(n²) worst/avg, O(n) best (already sorted) | **Space:** O(1)

---

## 21. Selection Sort

**Theory:** Find the minimum element in the unsorted portion and swap it to the front. Repeat for each position.

```python
def selection_sort(arr: list) -> list:
    n = len(arr)
    for i in range(n):
        min_idx = i
        for j in range(i + 1, n):
            if arr[j] < arr[min_idx]:
                min_idx = j
        arr[i], arr[min_idx] = arr[min_idx], arr[i]
    return arr
```
**Time:** O(n²) always | **Space:** O(1)

---

## 22. Insertion Sort

**Theory:** Build the sorted array one element at a time — take the next element and insert it into its correct position among the already-sorted elements to its left. Efficient for small or nearly-sorted datasets.

```python
def insertion_sort(arr: list) -> list:
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key
    return arr
```
**Time:** O(n²) worst/avg, O(n) best | **Space:** O(1)

---

## 23. Fibonacci (Iterative and Recursive)

**Theory:** Naive recursion recomputes the same subproblems exponentially (O(2^n)). Iteration or memoization brings it down to O(n). Mention this trade-off — interviewers love it.

```python
# Iterative - O(n) time, O(1) space
def fibonacci_iterative(n: int) -> int:
    if n <= 1:
        return n
    a, b = 0, 1
    for _ in range(2, n + 1):
        a, b = b, a + b
    return b

# Recursive - O(2^n) time, O(n) space (call stack)
def fibonacci_recursive(n: int) -> int:
    if n <= 1:
        return n
    return fibonacci_recursive(n - 1) + fibonacci_recursive(n - 2)

# Recursive + memoization - O(n) time, O(n) space
from functools import lru_cache

@lru_cache(maxsize=None)
def fibonacci_memo(n: int) -> int:
    if n <= 1:
        return n
    return fibonacci_memo(n - 1) + fibonacci_memo(n - 2)
```

---

## 24. Factorial (Iterative and Recursive)

```python
# Iterative
def factorial_iterative(n: int) -> int:
    result = 1
    for i in range(2, n + 1):
        result *= i
    return result

# Recursive
def factorial_recursive(n: int) -> int:
    if n <= 1:
        return 1
    return n * factorial_recursive(n - 1)
```
**Time:** O(n) both | **Space:** O(1) iterative, O(n) recursive (call stack)

---

## 25. Flatten a Nested List Using Recursion

**Theory:** For each element, if it's itself a list, recurse into it; otherwise, add it to the result. Classic recursion + `isinstance` check pattern.

```python
def flatten_list(nested: list) -> list:
    result = []
    for item in nested:
        if isinstance(item, list):
            result.extend(flatten_list(item))
        else:
            result.append(item)
    return result

# Example
# flatten_list([1, [2, 3, [4, 5]], 6]) -> [1, 2, 3, 4, 5, 6]
```
**Time:** O(n) where n = total number of elements | **Space:** O(n) for result + O(depth) call stack

---

## Quick Revision Table

| # | Problem | Optimal Time | Optimal Space |
|---|---------|--------------|----------------|
| 1 | Reverse string | O(n) | O(n) |
| 2 | Reverse list | O(n) | O(1) |
| 3 | Palindrome check | O(n) | O(1) |
| 4 | Largest element | O(n) | O(1) |
| 5 | Smallest element | O(n) | O(1) |
| 6 | Second largest | O(n) | O(1) |
| 7 | Min & max together | O(n) | O(1) |
| 8 | Sum of array | O(n) | O(1) |
| 9 | Average of array | O(n) | O(1) |
| 10 | Remove duplicates | O(n) | O(n) |
| 11 | Find duplicates | O(n) | O(n) |
| 12 | Element frequency | O(n) | O(n) |
| 13 | Char frequency | O(n) | O(n) |
| 14 | First non-repeating char | O(n) | O(n) |
| 15 | Missing number | O(n) | O(1) |
| 16 | Move zeros to end | O(n) | O(1) |
| 17 | Merge sorted arrays | O(n+m) | O(n+m) |
| 18 | Linear search | O(n) | O(1) |
| 19 | Binary search | O(log n) | O(1) |
| 20 | Bubble sort | O(n²) | O(1) |
| 21 | Selection sort | O(n²) | O(1) |
| 22 | Insertion sort | O(n²) | O(1) |
| 23 | Fibonacci | O(n) | O(1)/O(n) |
| 24 | Factorial | O(n) | O(1)/O(n) |
| 25 | Flatten nested list | O(n) | O(n) |

**Interview tip:** Always state time/space complexity out loud before or after coding — interviewers weigh this as much as the code itself. If asked to optimize, mention the naive approach first, then explain why your optimized version is better.
