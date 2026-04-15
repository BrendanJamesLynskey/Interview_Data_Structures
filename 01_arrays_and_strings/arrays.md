# Arrays

## Overview

Arrays are the most fundamental data structure in computer science, providing contiguous memory storage with constant-time indexed access. This section covers static and dynamic arrays, common array techniques including two-pointer and sliding window, and the algorithmic patterns that appear frequently in interviews.

---

### Q1. What is the difference between a static array and a dynamic array?

**Answer:**

A static array has a fixed size determined at allocation time. The memory is allocated as a single contiguous block and cannot be resized. In C, `int arr[100]` allocates 100 integers on the stack. In Java, `int[] arr = new int[100]` allocates on the heap but is still fixed-size.

A dynamic array (such as Python's `list`, Java's `ArrayList`, or C++'s `std::vector`) automatically resizes when the number of elements exceeds the current capacity. It maintains a contiguous block of memory internally but allocates a larger block (typically 2x the current capacity) when full, copies existing elements to the new block, and frees the old one.

| Operation | Static Array | Dynamic Array |
|-----------|-------------|---------------|
| Access by index | O(1) | O(1) |
| Append | N/A (fixed) | Amortised O(1) |
| Insert at index | O(n) | O(n) |
| Delete at index | O(n) | O(n) |
| Memory overhead | None | Up to 2x |

```python
# Python list is a dynamic array
arr = []
for i in range(10):
    arr.append(i)  # amortised O(1)
    print(f"len={len(arr)}, capacity>={len(arr)}")
```

---

### Q2. Explain amortised O(1) time complexity for dynamic array appends.

**Answer:**

When a dynamic array is full and we append an element, a resize operation occurs that costs O(n) because all existing elements must be copied to the new, larger allocation. However, if the array doubles in capacity on each resize, the expensive copy operations happen infrequently enough that the average cost per append is O(1).

The formal argument uses the aggregate method. Suppose we start with capacity 1 and perform n appends. Resizes occur at sizes 1, 2, 4, 8, ..., up to 2^k where 2^k <= n. The total copy cost is 1 + 2 + 4 + ... + 2^k = 2^(k+1) - 1 < 2n. Adding the n constant-time appends that do not trigger a resize, the total work is at most 3n. Dividing by n operations gives an amortised cost of O(1) per append.

If the growth factor were only 1 + epsilon for small epsilon, the amortised cost would still be O(1) but with a larger constant factor. In practice, growth factors of 1.5 (used by some C++ implementations) or 2.0 (used by Python and Java) represent different tradeoffs between memory waste and copy frequency.

---

### Q3. What is the two-pointer technique and when is it used?

**Answer:**

The two-pointer technique uses two index variables that traverse the array, typically from opposite ends or from the same starting point at different speeds. It is used to solve problems on sorted arrays or to partition arrays in-place, often reducing an O(n^2) brute-force approach to O(n).

**Common patterns:**

1. **Opposite ends:** Start one pointer at the beginning and one at the end, move them inward. Used for problems like Two Sum on a sorted array or container with most water.

2. **Same direction (fast/slow):** Both pointers start at the beginning. The fast pointer advances on every step; the slow pointer advances only when a condition is met. Used for removing duplicates in-place or partitioning.

```python
# Two Sum on a sorted array — O(n) with two pointers
def two_sum_sorted(nums: list[int], target: int) -> list[int]:
    left, right = 0, len(nums) - 1
    while left < right:
        total = nums[left] + nums[right]
        if total == target:
            return [left, right]
        elif total < target:
            left += 1
        else:
            right -= 1
    return []

# Remove duplicates in-place — fast/slow pointers
def remove_duplicates(nums: list[int]) -> int:
    if not nums:
        return 0
    slow = 0
    for fast in range(1, len(nums)):
        if nums[fast] != nums[slow]:
            slow += 1
            nums[slow] = nums[fast]
    return slow + 1
```

---

### Q4. Explain the sliding window technique with examples.

**Answer:**

The sliding window technique maintains a window (a contiguous subarray) defined by two pointers that slide across the array. The window expands by advancing the right pointer and contracts by advancing the left pointer. It is used for subarray/substring problems where we need to find an optimal contiguous segment satisfying some constraint.

**Fixed-size window:** The window has a constant size k. We compute the initial window, then slide it by adding the next element and removing the trailing element.

**Variable-size window:** The window grows and shrinks based on a condition. Typically, expand the right pointer until a condition is violated, then shrink from the left until the condition is restored.

```python
# Maximum sum subarray of size k — fixed window
def max_sum_subarray(nums: list[int], k: int) -> int:
    window_sum = sum(nums[:k])
    max_sum = window_sum
    for i in range(k, len(nums)):
        window_sum += nums[i] - nums[i - k]
        max_sum = max(max_sum, window_sum)
    return max_sum

# Longest substring without repeating characters — variable window
def longest_unique_substring(s: str) -> int:
    char_index = {}
    left = 0
    max_len = 0
    for right, char in enumerate(s):
        if char in char_index and char_index[char] >= left:
            left = char_index[char] + 1
        char_index[char] = right
        max_len = max(max_len, right - left + 1)
    return max_len
```

Time complexity for both patterns is O(n) because each element is visited at most twice (once by each pointer).

---

### Q5. How do you rotate an array by k positions in O(n) time and O(1) space?

**Answer:**

The reversal algorithm rotates an array in-place using three reversals. To rotate right by k positions:

1. Reverse the entire array.
2. Reverse the first k elements.
3. Reverse the remaining n - k elements.

```python
def rotate(nums: list[int], k: int) -> None:
    n = len(nums)
    k %= n  # handle k > n

    def reverse(left: int, right: int) -> None:
        while left < right:
            nums[left], nums[right] = nums[right], nums[left]
            left += 1
            right -= 1

    reverse(0, n - 1)      # [1,2,3,4,5] -> [5,4,3,2,1]
    reverse(0, k - 1)      # [5,4,3,2,1] -> [4,5,3,2,1] (k=2)
    reverse(k, n - 1)      # [4,5,3,2,1] -> [4,5,1,2,3]
```

**Why it works:** Reversing the entire array puts the last k elements at the front and the first n-k elements at the back, but both groups are in reverse order. The second and third reversals restore the correct order within each group.

---

### Q6. How do you find the majority element in an array?

**Answer:**

The majority element appears more than n/2 times. Boyer-Moore Voting Algorithm finds it in O(n) time and O(1) space.

The algorithm maintains a candidate and a count. When count is zero, the current element becomes the candidate. When the current element matches the candidate, increment count; otherwise, decrement count. The candidate at the end is the majority element (assuming one exists).

```python
def majority_element(nums: list[int]) -> int:
    candidate = None
    count = 0
    for num in nums:
        if count == 0:
            candidate = num
        count += 1 if num == candidate else -1
    return candidate
```

**Intuition:** The majority element occurs more than n/2 times, so even if every other element "cancels" one occurrence of the majority, there will still be occurrences left over. The algorithm effectively pairs up different elements and cancels them; the majority element survives because it has more occurrences than all others combined.

---

### Q7. How do you merge two sorted arrays in-place?

**Answer:**

Given `nums1` with m elements followed by n zeroes (placeholder space) and `nums2` with n elements, merge them into `nums1` in sorted order. Work backwards from the end of `nums1` to avoid overwriting unprocessed elements.

```python
def merge(nums1: list[int], m: int, nums2: list[int], n: int) -> None:
    i, j, k = m - 1, n - 1, m + n - 1
    while i >= 0 and j >= 0:
        if nums1[i] > nums2[j]:
            nums1[k] = nums1[i]
            i -= 1
        else:
            nums1[k] = nums2[j]
            j -= 1
        k -= 1
    # Copy remaining elements from nums2 (nums1 elements already in place)
    while j >= 0:
        nums1[k] = nums2[j]
        j -= 1
        k -= 1
```

Time: O(m + n). Space: O(1). The key insight is that filling from the back guarantees we never overwrite an element from `nums1` that has not yet been processed.

---

### Q8. What is the Kadane's algorithm and what problem does it solve?

**Answer:**

Kadane's algorithm finds the maximum sum contiguous subarray in O(n) time and O(1) space. It is a dynamic programming approach where we maintain the maximum sum ending at each position.

At each index, we decide whether to extend the previous subarray or start a new one. If the running sum becomes negative, it is better to start fresh.

```python
def max_subarray(nums: list[int]) -> int:
    max_sum = nums[0]
    current_sum = nums[0]
    for i in range(1, len(nums)):
        current_sum = max(nums[i], current_sum + nums[i])
        max_sum = max(max_sum, current_sum)
    return max_sum
```

**Recurrence:** `dp[i] = max(nums[i], dp[i-1] + nums[i])` where `dp[i]` is the maximum subarray sum ending at index i. Since each `dp[i]` depends only on `dp[i-1]`, we need only a single variable.

**Variants:**
- Return the subarray itself: track start and end indices.
- Maximum circular subarray: answer is max(Kadane's result, total_sum - min_subarray_sum).
- Maximum product subarray: track both max and min products (because a negative times a negative is positive).

---

### Q9. How do you find the first missing positive integer in an unsorted array?

**Answer:**

The key insight is that the answer must be in the range [1, n+1] where n is the array length. We use the array itself as a hash table by placing each positive integer i at index i-1.

```python
def first_missing_positive(nums: list[int]) -> int:
    n = len(nums)
    # Place each number in its correct position
    for i in range(n):
        while 1 <= nums[i] <= n and nums[nums[i] - 1] != nums[i]:
            correct = nums[i] - 1
            nums[i], nums[correct] = nums[correct], nums[i]
    # Find the first position where nums[i] != i + 1
    for i in range(n):
        if nums[i] != i + 1:
            return i + 1
    return n + 1
```

Time: O(n) because each element is swapped at most once into its correct position. Space: O(1) since we reuse the input array. This technique of using the array as its own hash map is a powerful pattern known as cyclic sort.

---

### Q10. How do you find all pairs in an array that sum to a target value?

**Answer:**

There are three main approaches:

**1. Hash set — O(n) time, O(n) space:**
```python
def two_sum(nums: list[int], target: int) -> list[tuple[int, int]]:
    seen = set()
    result = set()
    for num in nums:
        complement = target - num
        if complement in seen:
            result.add((min(num, complement), max(num, complement)))
        seen.add(num)
    return list(result)
```

**2. Sorting + two pointers — O(n log n) time, O(1) space:**
```python
def two_sum_sorted(nums: list[int], target: int) -> list[tuple[int, int]]:
    nums.sort()
    left, right = 0, len(nums) - 1
    result = []
    while left < right:
        total = nums[left] + nums[right]
        if total == target:
            result.append((nums[left], nums[right]))
            left += 1
            right -= 1
            while left < right and nums[left] == nums[left - 1]:
                left += 1
        elif total < target:
            left += 1
        else:
            right -= 1
    return result
```

The hash set approach is preferred when the array is unsorted and we need O(n) time. The two-pointer approach is preferred when we want O(1) extra space or the array is already sorted.

---

### Q11. Explain the prefix sum technique and its applications.

**Answer:**

A prefix sum array stores cumulative sums so that the sum of any subarray can be computed in O(1) time after O(n) preprocessing.

```python
def build_prefix_sum(nums: list[int]) -> list[int]:
    prefix = [0] * (len(nums) + 1)
    for i in range(len(nums)):
        prefix[i + 1] = prefix[i] + nums[i]
    return prefix

# Sum of nums[left:right+1] = prefix[right+1] - prefix[left]
```

**Applications:**
- Range sum queries: O(1) per query after O(n) preprocessing.
- Subarray sum equals k: use a hash map of prefix sums to find pairs where `prefix[j] - prefix[i] = k`.
- 2D prefix sums: extend to matrices for O(1) rectangular region sums.

```python
# Count subarrays with sum equal to k
def subarray_sum(nums: list[int], k: int) -> int:
    count = 0
    prefix_sum = 0
    sum_count = {0: 1}
    for num in nums:
        prefix_sum += num
        if prefix_sum - k in sum_count:
            count += sum_count[prefix_sum - k]
        sum_count[prefix_sum] = sum_count.get(prefix_sum, 0) + 1
    return count
```

---

### Q12. How do you find the product of all elements except self without division?

**Answer:**

Build two arrays: `left_products[i]` = product of all elements to the left of i, and `right_products[i]` = product of all elements to the right. The result at each index is `left_products[i] * right_products[i]`.

For O(1) extra space (excluding the output), compute left products into the result array, then make a backwards pass multiplying by right products accumulated in a single variable.

```python
def product_except_self(nums: list[int]) -> list[int]:
    n = len(nums)
    result = [1] * n

    # Left pass: result[i] = product of nums[0..i-1]
    left = 1
    for i in range(n):
        result[i] = left
        left *= nums[i]

    # Right pass: multiply by product of nums[i+1..n-1]
    right = 1
    for i in range(n - 1, -1, -1):
        result[i] *= right
        right *= nums[i]

    return result
```

Time: O(n). Space: O(1) extra (the output array does not count as extra space by convention).

---

### Q13. What is the Dutch National Flag problem and how do you solve it?

**Answer:**

Given an array containing only 0s, 1s, and 2s, sort it in a single pass using three pointers. This is also known as three-way partitioning, which is the basis for optimised quicksort when there are many duplicate elements.

```python
def sort_colors(nums: list[int]) -> None:
    low, mid, high = 0, 0, len(nums) - 1
    while mid <= high:
        if nums[mid] == 0:
            nums[low], nums[mid] = nums[mid], nums[low]
            low += 1
            mid += 1
        elif nums[mid] == 1:
            mid += 1
        else:  # nums[mid] == 2
            nums[mid], nums[high] = nums[high], nums[mid]
            high -= 1
            # Do not increment mid — the swapped element needs to be examined
```

The invariant is: elements before `low` are 0, elements between `low` and `mid` are 1, elements after `high` are 2, and elements between `mid` and `high` are unexamined. Time: O(n). Space: O(1).

---

### Q14. How do you find the k-th largest element in an unsorted array?

**Answer:**

**Quickselect (average O(n), worst O(n^2)):**

Quickselect is a partial quicksort. Partition the array around a pivot. If the pivot lands at position n-k, we are done. Otherwise, recurse into the correct half.

```python
import random

def find_kth_largest(nums: list[int], k: int) -> int:
    target = len(nums) - k

    def quickselect(left: int, right: int) -> int:
        pivot_idx = random.randint(left, right)
        nums[pivot_idx], nums[right] = nums[right], nums[pivot_idx]
        pivot = nums[right]
        store = left
        for i in range(left, right):
            if nums[i] < pivot:
                nums[i], nums[store] = nums[store], nums[i]
                store += 1
        nums[store], nums[right] = nums[right], nums[store]
        if store == target:
            return nums[store]
        elif store < target:
            return quickselect(store + 1, right)
        else:
            return quickselect(left, store - 1)

    return quickselect(0, len(nums) - 1)
```

**Heap approach (O(n log k)):** Maintain a min-heap of size k. The root is the k-th largest.

```python
import heapq

def find_kth_largest_heap(nums: list[int], k: int) -> int:
    return heapq.nlargest(k, nums)[-1]
```

For interviews, discuss tradeoffs: Quickselect has better average case but worse worst case. The heap approach is more predictable and better when k is much smaller than n.

---

### Q15. How do you find the intersection and union of two sorted arrays?

**Answer:**

Use two pointers, one for each array, advancing the pointer at the smaller element.

```python
def intersection(a: list[int], b: list[int]) -> list[int]:
    result = []
    i = j = 0
    while i < len(a) and j < len(b):
        if a[i] == b[j]:
            if not result or result[-1] != a[i]:  # skip duplicates
                result.append(a[i])
            i += 1
            j += 1
        elif a[i] < b[j]:
            i += 1
        else:
            j += 1
    return result

def union(a: list[int], b: list[int]) -> list[int]:
    result = []
    i = j = 0
    while i < len(a) and j < len(b):
        if a[i] < b[j]:
            if not result or result[-1] != a[i]:
                result.append(a[i])
            i += 1
        elif a[i] > b[j]:
            if not result or result[-1] != b[j]:
                result.append(b[j])
            j += 1
        else:
            if not result or result[-1] != a[i]:
                result.append(a[i])
            i += 1
            j += 1
    while i < len(a):
        if not result or result[-1] != a[i]:
            result.append(a[i])
        i += 1
    while j < len(b):
        if not result or result[-1] != b[j]:
            result.append(b[j])
        j += 1
    return result
```

Time: O(m + n) for both operations. This is optimal for sorted arrays. For unsorted arrays, use hash sets for O(m + n) average time.

---

### Q16. How do you trap rainwater given an elevation map?

**Answer:**

Given an array of non-negative integers representing bar heights, compute the total water trapped. The water above each bar is `min(max_left, max_right) - height[i]`.

**Two-pointer approach — O(n) time, O(1) space:**

```python
def trap(height: list[int]) -> int:
    left, right = 0, len(height) - 1
    left_max = right_max = 0
    water = 0
    while left < right:
        if height[left] < height[right]:
            if height[left] >= left_max:
                left_max = height[left]
            else:
                water += left_max - height[left]
            left += 1
        else:
            if height[right] >= right_max:
                right_max = height[right]
            else:
                water += right_max - height[right]
            right -= 1
    return water
```

**Intuition:** When `height[left] < height[right]`, the water at `left` is bounded by `left_max` (because the right side is at least as high). We can safely compute the water contribution at `left` and advance it. The symmetric argument applies to the right pointer.

---

### Q17. What are the time complexities of common array operations in Python?

**Answer:**

| Operation | Average | Worst | Notes |
|-----------|---------|-------|-------|
| `list[i]` | O(1) | O(1) | Direct memory access |
| `list.append(x)` | O(1)* | O(n) | Amortised O(1) |
| `list.insert(i, x)` | O(n) | O(n) | Shifts elements right |
| `list.pop()` | O(1) | O(1) | Remove from end |
| `list.pop(i)` | O(n) | O(n) | Shifts elements left |
| `x in list` | O(n) | O(n) | Linear scan |
| `list.sort()` | O(n log n) | O(n log n) | Timsort |
| `list[a:b]` | O(b-a) | O(b-a) | Creates new list |
| `list.extend(other)` | O(k) | O(k) | k = len(other) |
| `list.reverse()` | O(n) | O(n) | In-place |

Python's `list` is implemented as a dynamic array of pointers. Each element is a pointer to a Python object, so `list[i]` is a pointer dereference plus an object lookup. For numerical arrays, `array.array` or NumPy arrays store raw values contiguously for better cache performance.

---

### Q18. How do you find the smallest subarray with a sum greater than or equal to a target?

**Answer:**

Use a variable-size sliding window. Expand the right pointer to increase the sum. When the sum meets or exceeds the target, shrink from the left while recording the minimum length.

```python
def min_subarray_len(target: int, nums: list[int]) -> int:
    left = 0
    current_sum = 0
    min_len = float('inf')
    for right in range(len(nums)):
        current_sum += nums[right]
        while current_sum >= target:
            min_len = min(min_len, right - left + 1)
            current_sum -= nums[left]
            left += 1
    return min_len if min_len != float('inf') else 0
```

Time: O(n) because the left pointer advances at most n times across all iterations. Space: O(1).

---

### Q19. How do you merge overlapping intervals?

**Answer:**

Sort intervals by start time, then iterate and merge overlapping intervals.

```python
def merge_intervals(intervals: list[list[int]]) -> list[list[int]]:
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0]]
    for start, end in intervals[1:]:
        if start <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])
    return merged
```

Time: O(n log n) for sorting. Space: O(n) for the output. This pattern appears frequently in calendar/scheduling problems.

---

### Q20. How do you implement a sparse array efficiently?

**Answer:**

A sparse array has mostly zero or default values. Instead of storing all elements, store only non-default values using a dictionary.

```python
class SparseArray:
    def __init__(self, size: int, default=0):
        self.size = size
        self.default = default
        self.data = {}  # index -> value

    def get(self, index: int):
        if index < 0 or index >= self.size:
            raise IndexError("Index out of range")
        return self.data.get(index, self.default)

    def set(self, index: int, value):
        if index < 0 or index >= self.size:
            raise IndexError("Index out of range")
        if value == self.default:
            self.data.pop(index, None)
        else:
            self.data[index] = value

    def dot_product(self, other: 'SparseArray') -> int:
        # Iterate over the sparser of the two arrays
        if len(self.data) > len(other.data):
            return other.dot_product(self)
        result = 0
        for idx, val in self.data.items():
            if idx in other.data:
                result += val * other.data[idx]
        return result
```

Space: O(k) where k is the number of non-default elements. Dot product is O(min(k1, k2)) which is much better than O(n) when both arrays are sparse. This is the principle behind sparse matrix formats like CSR and COO used in machine learning frameworks.
