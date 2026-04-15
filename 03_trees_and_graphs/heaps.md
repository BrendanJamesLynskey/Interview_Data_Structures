# Heaps

## Overview

A heap is a complete binary tree that satisfies the heap property: in a min-heap, every parent is less than or equal to its children; in a max-heap, every parent is greater than or equal to its children. Heaps are the standard implementation of priority queues and are central to many algorithms including heap sort, Dijkstra's, and k-way merge.

---

### Q1. What is a binary heap and how is it stored in an array?

**Answer:**

A binary heap is a complete binary tree satisfying the heap property. Because it is complete, it can be stored efficiently in a zero-indexed array with no wasted space:

- Parent of node at index i: `(i - 1) // 2`
- Left child of node at index i: `2 * i + 1`
- Right child of node at index i: `2 * i + 2`

```
        1             Array: [1, 3, 5, 7, 9, 8]
       / \
      3    5          Index:  0  1  2  3  4  5
     / \  /
    7   9 8
```

**Advantages of array representation:**
- No pointer overhead (saves ~16 bytes per node vs tree representation).
- Excellent cache locality because elements are stored contiguously.
- Parent/child navigation uses simple arithmetic instead of pointer dereferencing.
- Complete binary trees have no wasted array positions.

---

### Q2. How do the sift-up and sift-down operations work?

**Answer:**

**Sift-up (bubble up):** Used after insertion. The new element is placed at the end of the array and swapped upward with its parent until the heap property is restored.

**Sift-down (bubble down):** Used after extracting the root. The last element replaces the root and is swapped downward with the smaller child (min-heap) until the heap property is restored.

```python
class MinHeap:
    def __init__(self):
        self.data = []

    def _sift_up(self, i: int) -> None:
        while i > 0:
            parent = (i - 1) // 2
            if self.data[i] < self.data[parent]:
                self.data[i], self.data[parent] = self.data[parent], self.data[i]
                i = parent
            else:
                break

    def _sift_down(self, i: int) -> None:
        n = len(self.data)
        while True:
            smallest = i
            left = 2 * i + 1
            right = 2 * i + 2
            if left < n and self.data[left] < self.data[smallest]:
                smallest = left
            if right < n and self.data[right] < self.data[smallest]:
                smallest = right
            if smallest == i:
                break
            self.data[i], self.data[smallest] = self.data[smallest], self.data[i]
            i = smallest

    def push(self, val) -> None:
        self.data.append(val)
        self._sift_up(len(self.data) - 1)

    def pop(self) -> int:
        if len(self.data) == 1:
            return self.data.pop()
        root = self.data[0]
        self.data[0] = self.data.pop()
        self._sift_down(0)
        return root

    def peek(self) -> int:
        return self.data[0]
```

Both sift-up and sift-down are O(log n) because the height of a complete binary tree is floor(log2(n)).

---

### Q3. Why is building a heap O(n) and not O(n log n)?

**Answer:**

**Naive analysis:** Insert n elements one by one, each taking O(log n). Total: O(n log n).

**Bottom-up build (heapify):** Start from the last internal node and sift down each node. Most nodes are near the bottom of the tree and require few swaps.

```python
def build_heap(arr: list[int]) -> None:
    n = len(arr)
    # Start from last internal node
    for i in range(n // 2 - 1, -1, -1):
        sift_down(arr, i, n)

def sift_down(arr, i, n):
    while True:
        smallest = i
        left = 2 * i + 1
        right = 2 * i + 2
        if left < n and arr[left] < arr[smallest]:
            smallest = left
        if right < n and arr[right] < arr[smallest]:
            smallest = right
        if smallest == i:
            break
        arr[i], arr[smallest] = arr[smallest], arr[i]
        i = smallest
```

**Proof it is O(n):** At height h (counting from the bottom), there are at most n / 2^(h+1) nodes, each requiring at most h swaps. The total work is:

sum(h=0 to log n) of (n / 2^(h+1)) * h = (n/2) * sum(h=0 to inf) of h / 2^h = (n/2) * 2 = n

The sum converges because sum(h * x^h) = x / (1-x)^2 for |x| < 1, and with x = 1/2 this equals 2. Therefore the total work is O(n).

---

### Q4. How does heap sort work and what are its properties?

**Answer:**

Heap sort consists of two phases: build a max-heap from the array, then repeatedly extract the maximum and place it at the end.

```python
def heap_sort(arr: list[int]) -> None:
    n = len(arr)

    def sift_down(i: int, size: int) -> None:
        while True:
            largest = i
            left = 2 * i + 1
            right = 2 * i + 2
            if left < size and arr[left] > arr[largest]:
                largest = left
            if right < size and arr[right] > arr[largest]:
                largest = right
            if largest == i:
                break
            arr[i], arr[largest] = arr[largest], arr[i]
            i = largest

    # Build max-heap: O(n)
    for i in range(n // 2 - 1, -1, -1):
        sift_down(i, n)

    # Extract elements: O(n log n)
    for i in range(n - 1, 0, -1):
        arr[0], arr[i] = arr[i], arr[0]
        sift_down(0, i)
```

| Property | Value |
|----------|-------|
| Time (all cases) | O(n log n) |
| Space | O(1) in-place |
| Stable | No |
| Adaptive | No |

Heap sort is optimal in space but not cache-friendly compared to quicksort. It is used when guaranteed O(n log n) worst case and O(1) space are needed (e.g., introsort falls back to heap sort).

---

### Q5. How do you find the k largest elements in an array?

**Answer:**

**Approach 1 — Min-heap of size k (O(n log k)):**

Maintain a min-heap of size k. For each element, if it is larger than the heap's minimum, replace the minimum.

```python
import heapq

def k_largest(nums: list[int], k: int) -> list[int]:
    return heapq.nlargest(k, nums)

# Manual implementation
def k_largest_manual(nums: list[int], k: int) -> list[int]:
    heap = nums[:k]
    heapq.heapify(heap)
    for num in nums[k:]:
        if num > heap[0]:
            heapq.heapreplace(heap, num)
    return sorted(heap, reverse=True)
```

**Approach 2 — Quickselect (O(n) average):**

Partition to find the k-th largest, then return all elements to its right.

**Comparison:**
- Min-heap: O(n log k), good when k << n.
- Quickselect: O(n) average, O(n^2) worst case.
- Full sort: O(n log n), simplest but slowest.

---

### Q6. How do you merge k sorted lists using a heap?

**Answer:**

Use a min-heap to efficiently select the smallest element across all k lists.

```python
import heapq

def merge_k_sorted(lists: list[list[int]]) -> list[int]:
    heap = []
    for i, lst in enumerate(lists):
        if lst:
            heapq.heappush(heap, (lst[0], i, 0))

    result = []
    while heap:
        val, list_idx, elem_idx = heapq.heappop(heap)
        result.append(val)
        if elem_idx + 1 < len(lists[list_idx]):
            next_val = lists[list_idx][elem_idx + 1]
            heapq.heappush(heap, (next_val, list_idx, elem_idx + 1))

    return result
```

Time: O(N log k) where N is the total number of elements across all lists. The heap always has at most k elements, so each push/pop is O(log k). Space: O(k) for the heap.

---

### Q7. How do you find the median in a stream of numbers?

**Answer:**

Use two heaps: a max-heap for the lower half and a min-heap for the upper half. The median is either the top of the max-heap (odd count) or the average of both tops (even count).

```python
import heapq

class MedianFinder:
    def __init__(self):
        self.low = []   # max-heap (negated values)
        self.high = []  # min-heap

    def add_num(self, num: int) -> None:
        # Always add to max-heap first
        heapq.heappush(self.low, -num)
        # Move max of low to high
        heapq.heappush(self.high, -heapq.heappop(self.low))
        # Balance: low should have equal or one more element
        if len(self.high) > len(self.low):
            heapq.heappush(self.low, -heapq.heappop(self.high))

    def find_median(self) -> float:
        if len(self.low) > len(self.high):
            return -self.low[0]
        return (-self.low[0] + self.high[0]) / 2
```

add_num: O(log n). find_median: O(1). This is the canonical solution for the running median problem.

---

### Q8. What is a d-ary heap and when is it useful?

**Answer:**

A d-ary heap generalises the binary heap by allowing each node to have d children instead of 2.

**Tradeoffs:**
- **Sift-up:** O(log_d(n)) — faster because the tree is shorter.
- **Sift-down:** O(d * log_d(n)) — slower because we must compare with d children at each level.
- **Decrease-key:** O(log_d(n)) — faster.

For Dijkstra's algorithm, a d-ary heap with d = E/V (where E = edges, V = vertices) gives optimal time complexity of O(E * log_{E/V}(V)). In practice, 4-ary heaps often outperform binary heaps due to better cache behaviour (fewer levels means fewer cache misses during sift-down).

```python
class DaryHeap:
    def __init__(self, d=4):
        self.d = d
        self.data = []

    def _parent(self, i):
        return (i - 1) // self.d

    def _children(self, i):
        start = self.d * i + 1
        return range(start, min(start + self.d, len(self.data)))

    def _sift_up(self, i):
        while i > 0:
            p = self._parent(i)
            if self.data[i] < self.data[p]:
                self.data[i], self.data[p] = self.data[p], self.data[i]
                i = p
            else:
                break

    def _sift_down(self, i):
        while True:
            smallest = i
            for c in self._children(i):
                if self.data[c] < self.data[smallest]:
                    smallest = c
            if smallest == i:
                break
            self.data[i], self.data[smallest] = self.data[smallest], self.data[i]
            i = smallest
```

---

### Q9. How do you implement a heap with decrease-key support?

**Answer:**

Standard Python heapq does not support decrease-key. Two approaches:

**Approach 1 — Lazy deletion:** Mark decreased entries as invalid, push new entries with updated priorities. When popping, skip invalid entries.

```python
import heapq

class LazyHeap:
    def __init__(self):
        self.heap = []
        self.entry_finder = {}
        self.REMOVED = '<removed>'
        self.counter = 0

    def push(self, key, priority):
        if key in self.entry_finder:
            self.remove(key)
        entry = [priority, self.counter, key]
        self.counter += 1
        self.entry_finder[key] = entry
        heapq.heappush(self.heap, entry)

    def remove(self, key):
        entry = self.entry_finder.pop(key)
        entry[-1] = self.REMOVED

    def pop(self):
        while self.heap:
            priority, count, key = heapq.heappop(self.heap)
            if key is not self.REMOVED:
                del self.entry_finder[key]
                return key, priority
        raise KeyError("pop from empty heap")
```

**Approach 2 — Index-tracked heap:** Maintain a map from keys to their array positions for O(log n) decrease-key.

---

### Q10. How do you find the k closest points to the origin?

**Answer:**

Use a max-heap of size k. Keep only the k closest points seen so far.

```python
import heapq

def k_closest(points: list[list[int]], k: int) -> list[list[int]]:
    # Max-heap of size k (negate distances)
    heap = []
    for x, y in points:
        dist = x * x + y * y  # no need for sqrt
        if len(heap) < k:
            heapq.heappush(heap, (-dist, x, y))
        elif -dist > heap[0][0]:
            heapq.heapreplace(heap, (-dist, x, y))
    return [[x, y] for _, x, y in heap]
```

Time: O(n log k). This is more efficient than sorting all points O(n log n) when k << n.

---

### Q11. How does Python's heapq module work internally?

**Answer:**

Python's `heapq` implements a min-heap using a regular list. Key functions:

```python
import heapq

# Core operations
heapq.heappush(heap, item)     # Push: O(log n)
heapq.heappop(heap)            # Pop min: O(log n)
heapq.heappushpop(heap, item)  # Push then pop: more efficient than separate ops
heapq.heapreplace(heap, item)  # Pop then push: more efficient than separate ops
heapq.heapify(list)            # Build heap in-place: O(n)

# Utility functions
heapq.nlargest(k, iterable)    # k largest: O(n log k)
heapq.nsmallest(k, iterable)   # k smallest: O(n log k)
heapq.merge(*iterables)        # Merge sorted iterables: lazy iterator
```

**Important notes:**
- There is no max-heap in Python. Use negated values: `heappush(h, -val)`.
- For custom objects, use tuples: `heappush(h, (priority, index, item))`. The index breaks ties to avoid comparing items that do not support comparison.
- `heapq.merge()` returns a lazy iterator, making it memory-efficient for merging sorted files.

---

### Q12. How do you implement a max-heap from scratch?

**Answer:**

```python
class MaxHeap:
    def __init__(self):
        self.data = []

    def push(self, val) -> None:
        self.data.append(val)
        self._sift_up(len(self.data) - 1)

    def pop(self) -> int:
        if len(self.data) == 1:
            return self.data.pop()
        root = self.data[0]
        self.data[0] = self.data.pop()
        self._sift_down(0)
        return root

    def peek(self) -> int:
        return self.data[0]

    def _sift_up(self, i: int) -> None:
        while i > 0:
            parent = (i - 1) // 2
            if self.data[i] > self.data[parent]:
                self.data[i], self.data[parent] = self.data[parent], self.data[i]
                i = parent
            else:
                break

    def _sift_down(self, i: int) -> None:
        n = len(self.data)
        while True:
            largest = i
            left = 2 * i + 1
            right = 2 * i + 2
            if left < n and self.data[left] > self.data[largest]:
                largest = left
            if right < n and self.data[right] > self.data[largest]:
                largest = right
            if largest == i:
                break
            self.data[i], self.data[largest] = self.data[largest], self.data[i]
            i = largest

    def __len__(self) -> int:
        return len(self.data)
```

---

### Q13. How do you find the k-th smallest element in a sorted matrix?

**Answer:**

The matrix is sorted row-wise and column-wise. Use a min-heap to efficiently explore elements in order.

```python
import heapq

def kth_smallest_matrix(matrix: list[list[int]], k: int) -> int:
    n = len(matrix)
    # Start with the first element of each row
    heap = [(matrix[i][0], i, 0) for i in range(min(n, k))]
    heapq.heapify(heap)

    for _ in range(k):
        val, row, col = heapq.heappop(heap)
        if col + 1 < n:
            heapq.heappush(heap, (matrix[row][col + 1], row, col + 1))

    return val
```

Time: O(k log min(n, k)). Space: O(min(n, k)).

**Binary search alternative:** Search for the value v such that exactly k elements are <= v. Count elements <= v in O(n) using the sorted property. Total: O(n log(max - min)).

---

### Q14. What is the difference between a heap and a balanced BST?

**Answer:**

| Property | Heap | Balanced BST |
|----------|------|-------------|
| Find min/max | O(1) for root | O(log n) |
| Insert | O(log n) | O(log n) |
| Delete min/max | O(log n) | O(log n) |
| Delete arbitrary | O(n) to find, O(log n) to remove | O(log n) |
| Search | O(n) | O(log n) |
| Space | Array (compact) | Nodes with pointers |
| Ordering | Partial (parent vs child) | Total (inorder) |
| Sorted traversal | O(n log n) | O(n) |

**Use a heap when:** You only need the min or max, not arbitrary element access. Priority queues, top-k problems, running median.

**Use a balanced BST when:** You need to search for arbitrary elements, iterate in sorted order, or find predecessors/successors. Ordered maps, sorted sets.

---

### Q15. How do you solve the task scheduler problem using a heap?

**Answer:**

Given tasks with a cooldown period n, find the minimum number of intervals needed to execute all tasks.

```python
import heapq
from collections import Counter, deque

def least_interval(tasks: list[str], n: int) -> int:
    counts = Counter(tasks)
    # Max-heap of remaining counts
    heap = [-count for count in counts.values()]
    heapq.heapify(heap)
    queue = deque()  # (available_time, count)
    time = 0

    while heap or queue:
        time += 1
        if heap:
            count = heapq.heappop(heap) + 1  # process one instance
            if count < 0:
                queue.append((time + n, count))
        if queue and queue[0][0] == time:
            heapq.heappush(heap, queue.popleft()[1])

    return time
```

**Mathematical approach:** The minimum intervals = max(len(tasks), (max_count - 1) * (n + 1) + count_of_max). This formula handles both the case where idle slots are needed and where they are not.

---

### Q16. How do you implement a Fibonacci heap conceptually?

**Answer:**

A Fibonacci heap is a collection of heap-ordered trees with lazy consolidation. It achieves amortised O(1) for insert, find-min, merge, and decrease-key, and amortised O(log n) for extract-min.

**Structure:**
- A circular doubly-linked list of root trees.
- Each node has a pointer to its parent, one child, and siblings (doubly linked).
- Each node stores a "mark" bit for cascading cuts.

**Key operations:**
- **Insert:** Add a new single-node tree to the root list. O(1).
- **Find-min:** Return the cached minimum pointer. O(1).
- **Merge:** Concatenate two root lists. O(1).
- **Extract-min:** Remove the min node, add its children to the root list, then consolidate trees of the same degree. Amortised O(log n).
- **Decrease-key:** Cut the node from its parent, add to root list, cascading cut if parent is marked. Amortised O(1).

**In practice,** Fibonacci heaps are rarely used because the constant factors are large, the implementation is complex, and cache performance is poor compared to binary heaps. Theoretically optimal for Dijkstra's algorithm: O(E + V log V) vs O(E log V) with a binary heap.

---

### Q17. How do you efficiently compute a running top-k?

**Answer:**

Maintain a min-heap of size k. New elements replace the minimum if they are larger.

```python
import heapq

class TopK:
    def __init__(self, k: int):
        self.k = k
        self.heap = []

    def add(self, val: int) -> None:
        if len(self.heap) < self.k:
            heapq.heappush(self.heap, val)
        elif val > self.heap[0]:
            heapq.heapreplace(self.heap, val)

    def get_top_k(self) -> list[int]:
        return sorted(self.heap, reverse=True)

    def get_kth_largest(self) -> int:
        return self.heap[0] if len(self.heap) == self.k else None
```

Each add is O(log k). Space is O(k). This is the standard approach for top-k in data streaming scenarios where you cannot store all elements.

---

### Q18. How do you reorganise a string so that no two adjacent characters are the same?

**Answer:**

Use a max-heap to always place the most frequent character, then prevent immediate reuse.

```python
import heapq
from collections import Counter

def reorganize_string(s: str) -> str:
    counts = Counter(s)
    # Check feasibility: max frequency must be <= (n+1) // 2
    max_count = max(counts.values())
    if max_count > (len(s) + 1) // 2:
        return ""

    # Max-heap
    heap = [(-count, char) for char, count in counts.items()]
    heapq.heapify(heap)
    result = []
    prev_count, prev_char = 0, ''

    while heap:
        count, char = heapq.heappop(heap)
        # Re-add previous character if it still has remaining count
        if prev_count < 0:
            heapq.heappush(heap, (prev_count, prev_char))
        result.append(char)
        prev_count = count + 1  # used one instance
        prev_char = char

    return ''.join(result)
```

Time: O(n log k) where k is the number of distinct characters.

---

### Q19. What is an indexed priority queue and where is it used?

**Answer:**

An indexed priority queue associates keys with priorities and supports decrease-key and increase-key in O(log n). Each key has at most one entry.

**Implementation:** Maintain three arrays:
- `keys[i]` = priority of key i
- `pq[j]` = key at position j in the heap
- `qp[key]` = position of key in the heap (inverse map)

```python
class IndexedMinPQ:
    def __init__(self, max_n: int):
        self.max_n = max_n
        self.n = 0
        self.keys = [None] * max_n
        self.pq = [0] * (max_n + 1)   # 1-indexed heap
        self.qp = [-1] * max_n         # inverse: key -> heap position

    def contains(self, key: int) -> bool:
        return self.qp[key] != -1

    def insert(self, key: int, priority) -> None:
        self.n += 1
        self.qp[key] = self.n
        self.pq[self.n] = key
        self.keys[key] = priority
        self._swim(self.n)

    def decrease_key(self, key: int, priority) -> None:
        self.keys[key] = priority
        self._swim(self.qp[key])

    def del_min(self) -> int:
        min_key = self.pq[1]
        self._swap(1, self.n)
        self.n -= 1
        self._sink(1)
        self.qp[min_key] = -1
        self.keys[min_key] = None
        return min_key

    def _swim(self, k):
        while k > 1 and self.keys[self.pq[k]] < self.keys[self.pq[k // 2]]:
            self._swap(k, k // 2)
            k //= 2

    def _sink(self, k):
        while 2 * k <= self.n:
            j = 2 * k
            if j < self.n and self.keys[self.pq[j + 1]] < self.keys[self.pq[j]]:
                j += 1
            if self.keys[self.pq[k]] <= self.keys[self.pq[j]]:
                break
            self._swap(k, j)
            k = j

    def _swap(self, i, j):
        self.pq[i], self.pq[j] = self.pq[j], self.pq[i]
        self.qp[self.pq[i]] = i
        self.qp[self.pq[j]] = j
```

**Used in:** Dijkstra's algorithm, Prim's MST algorithm, A* search — anywhere that decrease-key is needed for optimal performance.

---

### Q20. How do you merge k sorted arrays in O(N log k) using a tournament tree?

**Answer:**

A tournament tree (loser tree) is a complete binary tree where each internal node records the "loser" of a comparison between its children. The root's special position holds the overall winner.

```python
import heapq

def merge_k_arrays(arrays: list[list[int]]) -> list[int]:
    """Merge k sorted arrays using a heap-based k-way merge."""
    result = []
    # (value, array_index, element_index)
    heap = []
    for i, arr in enumerate(arrays):
        if arr:
            heap.append((arr[0], i, 0))
    heapq.heapify(heap)

    while heap:
        val, arr_idx, elem_idx = heapq.heappop(heap)
        result.append(val)
        if elem_idx + 1 < len(arrays[arr_idx]):
            heapq.heappush(heap, (arrays[arr_idx][elem_idx + 1], arr_idx, elem_idx + 1))

    return result
```

Time: O(N log k) where N = total elements. The heap always has at most k entries, so each operation is O(log k). This pattern is fundamental for external sorting where k sorted runs on disk need to be merged with limited memory.
